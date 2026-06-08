[TOC]

# 概念

*   channel：通道，操作MQ的工具
*   exchange：交换机，分发消息
*   queue：队列，缓存消息
*   virtual host：虚拟主机，租户

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-datadbind</artifactId>
</dependency>
```

## 简单队列

```mermaid
flowchart LR
    publisher(publisher) ---> queue[/queue/] ---> consumer
```

*   配置

```yaml
spring:
    rabbitmq:
        host: <ip>
        port: <port>
        virtual: <虚拟主机>
        username: <账号>
        password: <密码>
```

*   发送

```java
@Autowired
private RabbitTemplate rabbitTemplate;
@Test
public void testSimpleQueue(){
    rabbitTemplate.convertAndSend(<队列名>,<消息>)
}
```

*   消费

```java
@Component
public class SpringRabbitListerner{
    @RabbitListerner(queues = <队列名>)
    public void listenSimpleQueueMessage(String msg) throws InterruptedException{
        System.out.println("收到消息："+ msg)
    }
}
```

## 工作队列

> 写法同简单队列，配置不同

```mermaid
flowchart LR
    publisher(publisher) ---> queue[/queue/] ---> consumer1
    queue--->consumer2
```

```yaml
spring:
    rabbitmq:
        host: <ip>
        port: <port>
        virtual: <虚拟主机>
        username: <账号>
        password: <密码>
        listener:
            simple:
                # 预取数量
                prefetch: 1
```

## 发布订阅

### Fanout Exchange

> 所有绑定到同一个交换机上的队列都能收到消息

```mermaid
flowchart LR
    publisher(publisher) ---> exchange[(exchange)] ---> queue1[/queue1/] ---> consumer1
    exchange--->queue2[/queue2/]--->consumer2
```

*   配置绑定关系

```java
@Configuration
public class FanoutConfig{
    @Bean
    public fanoutExchange fanoutExchange(){
        return new FanoutExchange("hd.fanout");
    }
    @Bean
    public Queue fanoutQueue1(){
        return new Queue("fanout.queue1");
    }
    @Bean
    public Binding fanoutBinding1(Queue fanoutQueue1,fanoutExchange fanoutExchange){
        return BindingBuilder.bind(fanoutQueue1).to(fanoutExchange);
    }
    @Bean
    public Queue fanoutQueue2(){
        return new Queue("fanout.queue2");
    }
    @Bean
    public Binding fanoutBinding2(Queue fanoutQueue2,fanoutExchange fanoutExchange){
        return BindingBuilder.bind(fanoutQueue2).to(fanoutExchange);
    }
}
```

*   配置消费者

```java
@Component
public class SpringRabbitListerner{
    @RabbitListerner(queues = "fanout.queue1")
    public void listenFanoutQueueMessage1(String msg) throws InterruptedException{
        System.out.println("收到fanout.queue1消息："+ msg)
    }
    @RabbitListerner(queues = "fanout.queue2")
    public void listenFanoutQueueMessage2(String msg) throws InterruptedException{
        System.out.println("收到fanout.queue2消息："+ msg)
    }
}
```

*   配置发布者

```java
@Autowired
private RabbitTemplate rabbitTemplate;
@Test
@Test
public void testFanoutQueue(){
    rabbitTemplate.convertAndSend(fanoutExchange,"",<消息>)
}
```

### DirectExchange

> 交换机发送消息给指定交换机

```mermaid
flowchart LR
    publisher(publisher) ---> exchange[(exchange)] --->|bindingKey: 0和1| queue1[/queue1/] ---> consumer1
    exchange--->|bindingKey: 0和2| queue2[/queue2/]--->consumer2
```

*   配置消费者（注解方式绑定交换机和队列）

```java
@Component
public class SpringRabbitListerner{
    @RabbitListerner(bindings = @QueueBinding(
        value = @Queue(name = "direct.queue1"),
        exchange = @Exchange(name = "hd.direct",type = ExchangeTypes.Direct),
        key = {"0" , "1"}
    ))
    public void listenDirectQueueMessage1(String msg) throws InterruptedException{
        System.out.println("收到direct.queue1消息："+ msg)
    }
    @RabbitListerner(bindings = @QueueBinding(
        value = @Queue(name = "direct.queue2"),
        exchange = @Exchange(name = "hd.direct",type = ExchangeTypes.Direct),
        key = {"0" , "2"}
    ))
    public void listenDirectQueueMessage2(String msg) throws InterruptedException{
        System.out.println("收到direct.queue2消息："+ msg)
    }
}
```

*   配置发布者

```java
@Autowired
private RabbitTemplate rabbitTemplate;
@Test
public void testDirectQueue(){
    String routingKy = "1"
    rabbitTemplate.convertAndSend("hd.direct",routingKy,<消息>)
}
```

### TopicExchange

> 写法同DirectExchange，但routingKey是#.的组合，#代表多个单词，.为分隔符

```mermaid
flowchart LR
    publisher(publisher) ---> exchange[(exchange)] --->|bindingKey: china.#| queue1[/queue1/] ---> consumer1
    exchange--->|bindingKey: #.news| queue2[/queue2/]--->consumer2
```

*   配置消费者（注解方式绑定交换机和队列）

```java
@Component
public class SpringRabbitListerner{
    @RabbitListerner(bindings = @QueueBinding(
        value = @Queue(name = "topic.queue1"),
        exchange = @Exchange(name = "hd.topic",type = ExchangeTypes.TOPIC),
        key = "china.#"
    ))
    public void listenTopicQueueMessage1(String msg) throws InterruptedException{
        System.out.println("收到topic.queue1消息："+ msg)
    }
    @RabbitListerner(bindings = @QueueBinding(
        value = @Queue(name = "topic.queue2"),
        exchange = @Exchange(name = "hd.topic",type = ExchangeTypes.TOPIC),
        key = "#.news"
    ))
    public void listenTopicQueueMessage2(String msg) throws InterruptedException{
        System.out.println("收到topic.queue2消息："+ msg)
    }
}
```

*   配置发布者

```java
@Autowired
private RabbitTemplate rabbitTemplate;
@Test
public void testTopicQueue(){
    String routingKey = "china.news"
    rabbitTemplate.convertAndSend("hd.topic",routingKey,<消息>)
}
```

### 消息转换器

*   配置转换器

<!---->

    @Configuration
    public class MessageConverterConfiguration{
        @Bean
        public MessageConverter messageConverter{
            return new Jackson2JsonMessageConverter();
        }
    }

*   发送对象

```java
@Autowired
private RabbitTemplate rabbitTemplate;
@Test
public void testObjectQueue(){
    Map<String,Object> msg = new HashMap<>();
    msg.put("name","Lily");
    msg.put("age",20);
    rabbitTemplate.convertAndSend("object.queue",msg)
}
```

*   接收对象

```java
@Component
public class SpringRabbitListerner{
    @RabbitListerner(queues = "object.queue")
    public void listenObjectQueueMessage(Map<String,Object> msg) throws InterruptedException{
        System.out.println("收到消息："+ msg)
    }
}
```

