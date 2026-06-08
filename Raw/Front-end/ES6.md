### 1. set数组去重

```javascript
    let set = new Set( [1, 2, 2, 3]);
	// Array.from方法可以将 Set 结构转为数组。
    let newArr = Array.from(set); 
	// 使用展开语法将 Set 转换为 Array。
	let newArr = [...set]; 
    console.log(newArr); // [1, 2, 3]
```

### 2. reduce

> 数据累加

*   callback （执行数组中每个值的函数，包含四个参数）
    *   previousValue （上一次调用回调返回的值，或者是提供的初始值（initialValue））
    *   currentValue （数组中当前被处理的元素）
    *   index （当前元素在数组中的索引）
    *   array （调用 reduce 的数组）
*   initialValue （作为第一次调用 callback 的第一个参数。）

    arr.reduce(callback,\[initialValue])

### 3. flat & flatMap

> 多维数组解构 和 重构

```javascript
[1, 2, [3, [4, 5]]].flat()
// [1, 2, 3, [4, 5]]

[1, 2, [3, [4, 5]]].flat(2)
// [1, 2, 3, 4, 5]

[1, [2, [3]]].flat(Infinity)
// [1, 2, 3]

// 相当于 [[2, 4], [3, 6], [4, 8]].flat()
[2, 3, 4].flatMap((x) => [x, x * 2])
// [2, 4, 3, 6, 4, 8]

// 相当于 [[[2]], [[4]], [[6]], [[8]]].flat()
[1, 2, 3, 4].flatMap(x => [[x * 2]])
// [[2], [4], [6], [8]]
```

