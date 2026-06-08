### Vue3 项目框架搭建

> Vite、eslint、prettier、husky、commitlint、lint-staged、stylelint

#### 1. 使用`Vite`脚手架初始化项目

<https://cn.vitejs.dev/guide/>

```shell
pnpm create vite / --template antv
//选择vue-ts模板
```

```typescript
//vite.config.ts
server: {
    host: 'localhost',
    port: 7070,
    open: true
}
```

#### 2. 代码加入eslint校验，与prettier自动格式化

> eslint偏向于把控项目的代码质量，而prettier更偏向于统一项目的编码风格。eslint有小部分的代码格式化功能，一般和prettier结合使用

*   [x] 安装vscode插件 eslint 和 prettier

```shell
pnpm install eslint eslint-plugin-vue eslint-config-prettier prettier eslint-plugin-import eslint-plugin-prettier eslint-config-airbnb-base -D

eslint: ESLint的核心库
prettier: prettier格式化代码的核心库
eslint-config-airbnb-base	airbnb的代码规范（依赖plugin-import）
eslint-config-prettier		eslint结合prettier的格式化
eslint-plugin-vue			eslint在vue里的代码规范
eslint-plugin-import		项目里面支持eslint
eslint-plugin-prettier		将prettier结合进去eslint的插件
```

```json
//package.json
"scripts": {
	"lint:create": "eslint --init",
},
```

```shell
npm run lint:create

会自动创建一个.eslintrc.cjs文件
```

```shell
pnpm install typescript @typescript-eslint/parser @typescript-eslint/eslint-plugin eslint-import-resolver-alias @types/eslint @types/node -D

@typescript-eslint/parser				eslint解析器，解析typescript，检查规范typescript代码
@typescript-eslint/eslint-plugin		eslint插件，包含了各类定义好的检测typescript代码的规范
eslint-import-resolver-alias			让我们可以用import的时候使用@别名
```

#### 3. `eslintrc`文件的修改

> 因为`eslint`是 node 工具，所以文件名是`.cjs`结尾(commonjs 规范)——对应
> 的`.mjs`就是 ES Module 规范

```javascript
//eslintrc.cjs
module.exports = {
	// 环境:
	env: {
		// 浏览器
		browser: true,
		// 最新es语法
		es2021: true,
		// node环境
		node: true,
	},
	// 扩展的eslint规范语法，可以被继承的规则
	// 字符串数组：每个配置继承它前面的配置
	// 分别是：
	// eslint-plugin-vue提供的
	// eslint-config-airbnb-base提供的
	// eslint-config-prettier提供的
	// 前缀 eslint-config-, 可省略
	extends: [
		'plugin:vue/vue3-strongly-recommended',
		'airbnb-base',
		'prettier'
	],
	// eslint 会对我们的代码进行检验
	// parser的作用是将我们写的代码转换为ESTree（AST）
	// ESLint会对ESTree进行校验
	parser: 'vue-eslint-parser',
	// 解析器的配置项
	parserOptions: {
		// es的版本号，或者年份都可以
		ecmaVersion: 'latest',
		parser: '@typescript-eslint/parser',
		// 源码类型 默认是script，es模块用module
		sourceType: 'module',
		// 额外的语言类型
		ecmaFeatures: {
			tsx: true,
			jsx: true,
		},
	},
	// 全局自定义的宏，这样在源文件中使用全局变量就不会报错或者警告
	globals: {
		defineProps: 'readonly',
		defineEmits: 'readonly',
		defineExpose: 'readonly',
		withDefault: 'readonly',
	},
	// 插件
	// 前缀 eslint-plugin-, 可省略
	// vue官方提供了一个ESLint插件 eslint-plugin-vue，它提供了parser和rules
	// parser为 vue-eslint-parser，放在上面的parsr字段，rules放在extends字段里，选择合适的规则
	plugins: [
		'vue',
		'@typescript-eslint'
	],
	settings: {
		// 设置项目内的别名
		'import/reslover': {
			alias: {
				map: [
					['@', './src']
				],
			},
		},
		// 允许的扩展名
		'import/extensions': ['.js', '.jsx', '.ts', '.tsx', '.mjs'],
	},
	// 自定义规则，覆盖上面extends继承的第三方库的规则，根据组内成员灵活定义
	rules: {
		'import/no-extraneous-dependencies': 0,
		'no-param-reassing': 0,
		'vue/multi-word-commponent-names': 0,
		'vue/attribute-hyphenation': 0,
		'vue/v-on-event-hyphenation': 0,
	},
};
```

```json
//package.json
"scripts": {
	"lint": "eslint \"src/**/*.{js,vue,ts}\" --fix",
},
```

#### 4. 修改vite.config.js

```shell
pnpm install vite-plugin-eslint -D

vite的一个插件，让项目可以方便的得到eslint支持，完成eslint配置后，可以快速的将其集成进vite之中，便于在代码不符合eslint规范的第一时间看到提示
```

```typescript
//vite.config.js
import eslintPlugin from 'vite-plugin-eslint';
export default defineConfig({
	plugins: [eslintPlugin()],
});

```

#### 5. 修改添加常见配置文件

*   [x] 在根目录下新建.eslintrcignore

    \*.sh
    node\_modules
    \*.md
    \*.woff
    *.ttf
    .idea
    dist
    /public
    /docs
    .husky
    /bin
    .eslintrc.js
    prettier.config.js
    /src/mock/*

    # Logs

    logs
    *.log
    npm-debug.log*
    yarn-debug.log\*
    yarn-error.log\*
    pnpm-debug.log\*
    lerna-debug.log\*

    .DS\_Store
    dist-ssr
    \*.local

    /cypress/videos/
    /cypress/screenshots/

    # Editor directories and files

    .idea
    \*.suo
    \*.njsproj
    \*.sln
    \*.sw?

    components.d.ts

*   [x] 在根目录下新建.prettiercjs.js

```javascript
//.prettiercjs.js
module.exports = {
	// 一行最多多少字符
	printWidth: 80,
	// 使用2个空格缩进
	tabWidth: 2,
	// 使用tab缩进，不使用空格
	useTabs: true,
	// 行尾需要分号
	semi: true,
	// 使用单引号
	singleQuote: true,
	// 对象的key仅在必要时使用引号
	quoteProps: 'as-needed',
	// jsx不使用单引号，而使用双引号
	jsxSingleQuote: false,
	// 尾随逗号
	trailingComma: 'es5',
	// 大括号内的收尾需要空格
	bracketSpacing: true,
	// 箭头函数，只有一个参数的时候，也需要括号
	arrowParens: 'always',
	// 每个文件格式化的范围是文件的全部内容
	rangeStart: 0,
	rangeEnd: Infinity,
	// 不需要写文件开头的@prettier
	requirePragma: false,
	// 不需要自动在文件开头插入@prettier
	insertPragma: false,
	// 使用默认的折行标准
	proseWrap: 'always',
	// 根据显示样式决定html要不要折行
	htmlWhitespaceSensitivity: 'css',
	// 换行符使用lf
	endOfLine: 'lf',
};
```

*   [x] 在根目录下新建.prettierignore

    /dist/\*
    .local
    .output.js
    /node\_modules/\*\*
    src/.DS\_Store

    \*\*/*.svg
    \*\*/*.sh

    /public/\*
    components.d.ts

```json
//package.json
"scripts": {
	"prettier-format": "prettier --config .prettierrc.cjs \"src/**/*.{vue,js,ts}\" --write",
},
```

```json
//tsconfig.json
{
	"compilerOptions": {
		// 指定es的目标版本
		"target": "ESNext",
		"useDefineForClassFields": true,
		"module": "ESNext",
		// 决定如何处理模块
		"moduleResolution": "node",
		"strict": true,
		"jsx": "preserve",
		"sourceMap": true,
		"resolveJsonModule": true,
		"isolatedModules": true,
		"esModuleInterop": true,
		// 编译过程中需要引入的库文件的列表
		"lib": ["ESNext", "DOM", "DOM.Iterable"],
		// 默认所有可见的"@types"包会在编译过程中被包含进来
		"types": ["vite/client"],
		"skipLibCheck": true,
		"noEmit": true,
		// 解析非相对模块名的基准目录
		"baseUrl": ".",
		// 模块名到基于baseurl的路径映射的列表
		"paths": {
			"@/": ["scr/"],
			"*.ts": ["*"]
		}
	},
	"include": ["src/**/*.ts", "src/**/*.d.ts", "src/**/*.tsx", "src/**/*.vue"],
	"references": [{ "path": "./tsconfig.node.json" }]
}
```

#### 6. Husky、lint-staged、commitlint功能添加

> husky是一个位 git 客户端增加 hook 的工具，在一些 git 操作之前自动触发的函数
>
> <https://typicode.github.io/husky/#/>
>
> 如果我们希望在检测错误的同时，自动修复eslint语法错误，就可以通过后面钩子实现

> lint-staged过滤出 git 代码暂存区（被 git add 的文件）的工具，将所有暂存文件
> 的列表传递给任务

> commitlint是对我们 git commit 提交的注释进行校验的工具

```shell
pnpm install husky -D
```

```json
//package.json
"scripts": {
	"prepare": "husky install",
},
```

```shell
npm run prepare //初始化husky

npx husky set .husky/pre-commit "npx lint-staged" //设置pre-commit钩子下的命令为  npx lint-staged set改add为追加命令

pnpm install lint-staged -D //安装lint修复工具
```

```json
"lint-staged": {
	"*.{js,jsx,vue,ts,tsx}": [
		"npm run lint",
		"npm run prettier-format"
	]
}
```

```shell
pnpm install @commitlint/config-conventional @commitlint/cli -D
```

*   [x] 在根目录下新建一个config文件 commitlint.config.cjs

```javascript
//commitlint.config.cjs
/* 
使用命令规范 注意:后 空格
<type>(<subject>): <description> 
*/
module.exports = {
	extends: ['@commitlint/config-conventional'],
	// 规则元组数组的第一个元素表示错误等级 (level)，取值为 0 | 1 | 2
	// 0: 禁用这条规则
	// 1: 触发这条规则时 warning 提示
	// 2: 触发这条规则时 error 提示
	rules: {
		'type-enum': [
			2,
			'always',
			[
				'build', // 编译相修改
				'feat', // 新功能(feature)
				'fix', // 修复bug
				'update', // 更新某功能
				'refactor', // 重构
				'docs', // 文档
				'chore', // 构建过程或者辅助工具的变动,如增加依赖库等
				'style', // 样式修改
				'revert', // 撤销commit,回滚到上一个版本
				'perf', // 性能优化
				'test', // 测试(单元,集成测试)
				'ci', // 持续集成相关
			],
		],
		'type-case': [0], // 英文单词风格 'lower-case'
		'type-empty': [0], // type是否为空 'never'
		'scope-empty': [0], // scoped是否为空 'never'
		'scope-case': [0], // scope 的英文单词允许的风格
		'subject-full-stop': [0, 'never'], // subject 以指定的内容结尾
		'subject-case': [0, 'never'], // subject 的英文单词允许的风格
		'header-max-length': [0, 'always', 74], // header 允许的最大字符长度
	},
};
```

```shell
npx husky add .husky/commit-msg "npx --no -- commitlint --edit ${1}"
```

常用的 git hooks

*   pre-commit：由 git commit 调用，在 commit 之前执行
*   commit-msg：由 git commit 或 git merge 调用
*   pre-merge-commit：由 git merge 调用，在 merge 之前执行
*   pre-push：被 git push 调用，在 git push 之前执行，防止进行推送

#### 7. stylelint钩子

> CSS 检查器(linter)，帮助我们规避 CSS 代码中的错误并保持一致的编码风格
>
> <https://stylelint.io/user-guide/get-started>

*   [x] 安装vscode插件stylelint

```json
//vscode settings.json
{
	"editor.codeActionsOnSave": {
    "source.fixAll.stylelint": true
  },
	"stylelint.validate": [
		"css",
		"less",
		"scss",
		"vue"
	],
}
```

```shell
pnpm install stylelint stylelint-config-standard -D //下载插件和标准库

pnpm install postcss-html stylelint-config-[recommended,standard.strongly]-vue postcss -D //安装vue文件规则和css后编译文件规则

pnpm install sass stylelint-scss stylelint-config-[recommended,standard.strongly]-scss -D //对sass

pnpm install less stylelint-less stylelint-config-[recommended,standard.strongly]-less -D //对less
```

*   [x] 在根目录下新建 .stylelintrc.cjs

```javascript
//.stylelintrc.cjs
module.exports = {
	extends: ['stylelint-config-standard', 'stylelint-config-recommended-vue'],
	customSyntax: 'postcss-html',
	overrides: [
		// 若项目中存在scss文件，添加以下配置
		{
			files: ['*.scss', '**/*.scss'],
			customSyntax: 'postcss-scss',
			extends: ['stylelint-config-recommended-scss'],
		},
		// 若项目中存在less文件，添加以下配置
		{
			files: ['*.less', '**/*.less'],
			customSyntax: 'postcss-less',
			extends: ['stylelint-config-recommended-less'],
		},
	],
	rules: {
		'no-empty-source': null,
	},
};

```

```json
//package.json
"scripts": {
	"lint:css": "stylelint **/*.{html,vue,css,sass,scss,less} --fix",
},
```

```shell
pnpm install vite-plugin-stylelint -D
```

```json
//vite.config.ts

import stylelitPlugin from 'vite-plugin-stylelint';

plugins: [... stylelitPlugin()]
```

```json
//package.json
"lint-staged": {
	...
    "*.{vue,less,css,scss,sass}": [
      "npm run lint:css"
    ]
  }

```

*   [x] 在根目录下新建.stylelintignore

    /dist/\*
    /public/\*

    .husky
    .history

***

> ==husky在mac上不生效解决方案：chmod 777 .husky/\*==

#### 8. 环境变量和模式

> <https://cn.vitejs.dev/guide/env-and-mode.html#modes>

> 开发环境：dev
>
> 预发环境：pre
>
> 生产环境：pro

```json
//package.json
"scripts": {
	"build:pre": "vue-tsc --noEmit && vite build --mode staging", //打包测试环境
	"build:pro": "vue-tsc --noEmit && vite build --mode production" //打包正式环境
},
```

*   [x] 根目录下新建.env，.env.development，.env.staging，.env.production

    VITE\_APP\_KEY = 'develop'

