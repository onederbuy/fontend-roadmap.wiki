# 前端JavaScript规范

**如果你使用 ES5 请看: [ES5规范](https://github.com/onederbuy/fontend-roadmap/wiki/frontend-style-guide__javascript-es5)**

## 导航
- [vscode eslint](#vscode-eslint)
- [命名](#giveName)
- [缩进](#indent)
- [行尾换行符](#lineBreak)
- [变量](#variable)
- [对象](#object)
- [数组](#array)

- [](#)

## <a name="vscode-eslint">vscode eslint 结合</a>
1. 安装eslint npm包, 命令行执行:
参考: https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb-base
```bash
(
  export PKG=eslint-config-airbnb-base;
  npm info "$PKG@latest" peerDependencies --json | command sed 's/[\{\},]//g ; s/: /@/g' | xargs npm install --save-dev "$PKG@latest"
)
```

2. 项目根目录添加 `.eslintrc` 文件, 写入:
```json
{
  "extends": "airbnb-base"
}
```

3. 在 vscode 里安装插件: `ESLint`
`ESLint` 插件介绍: https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint

4. shift + cmd + p 执行 `ESLint: Enable ESLint`, 选择当前项目


## <a name="giveName">命名</a>
- 文件夹命名
使用短线分割的纯小写方式，如 `folder-name`.

- 文件命名
使用短线分割的纯小写方式，如 `js-file-name.js`.

- 处理后文件命名
使用原始文件命名与处理操作用'.'连接的纯小写命名方式，如 `file.min.js`.

- 类命名
使用大写驼峰式命名，如 `ClassName`.

- 函数命名
使用小写驼峰式命名，如 `functionName`.

- 变量命名
使用小写驼峰式命名，如 `variableName`.

## <a name="indent">缩进</a>
- 始终使用 **2** 个空格

## <a name="lineBreak">行尾换行符</a>
- `\r\n`

> vscode setting: `"files.eol": "\r\n",`

## <a name="variable">变量</a>
- 对引用变量以及常量使用 `const`

> 避免重新赋值

```js
// bad
var a = 1;
var b = 2;

// good
const a = 1;
const b = 2;
```

- 如果想对变量重新赋值, 使用 `let` 而不是 `var`

- 注意 `let` 和 `const` 是块级作用域

## <a name="object">对象</a>

- 创建对象的时候使用对象字面量
```js
// bad
const item = new Object();

// good
const item = {};
```

- 使用可计算属性名
```js
function getKey(k) {
  return `a key named ${k}`;
}

// bad
const obj = {
  id: 5,
  name: 'San Francisco',
};
obj[getKey('enabled')] = true;

// good
const obj = {
  id: 5,
  name: 'San Francisco',
  [getKey('enabled')]: true,
};
```

- 使用方法缩写
```js
// bad
const atom = {
  value: 1,

  addValue: function (value) {
    return atom.value + value;
  },
};

// good
const atom = {
  value: 1,

  addValue(value) {
    return atom.value + value;
  },
};
```

- 使用属性值缩写
```js
const lukeSkywalker = 'Luke Skywalker';

// bad
const obj = {
  lukeSkywalker: lukeSkywalker,
};

// good
const obj = {
  lukeSkywalker,
};
```

- 缩写的属性应该放在对象声明开头
```js
const anakinSkywalker = 'Anakin Skywalker';
const lukeSkywalker = 'Luke Skywalker';

// bad
const obj = {
  episodeOne: 1,
  twoJediWalkIntoACantina: 2,
  lukeSkywalker,
  episodeThree: 3,
  mayTheFourth: 4,
  anakinSkywalker,
};

// good
const obj = {
  lukeSkywalker,
  anakinSkywalker,
  episodeOne: 1,
  twoJediWalkIntoACantina: 2,
  episodeThree: 3,
  mayTheFourth: 4,
};
```

- 属性名只有在使用非法标识符的时候使用引号
```js
// bad
const bad = {
  'foo': 3,
  'bar': 4,
  'data-blah': 5,
};

// good
const good = {
  foo: 3,
  bar: 4,
  'data-blah': 5,
};
```

- 不要直接使用 `object.prototype` 上的方法, 比如 `hasOwnProperty`
> 因为这些方法可能会被覆盖重新

```js
// bad
console.log(object.hasOwnProperty(key));

// good
console.log(Object.prototype.hasOwnProperty.call(object, key));

// 也可以缓存起来
// best
const has = Object.prototype.hasOwnProperty; // cache the lookup once, in module scope.
/* or */
import has from 'has';
// ...
console.log(has.call(object, key));
```

- 使用 spread 操作符而不是 `Object.assign` 方法
```js
// bad
const original = { a: 1, b: 2 };
const copy = Object.assign({}, original, { c: 3 }); // copy => { a: 1, b: 2, c: 3 }

// good
const original = { a: 1, b: 2 };
const copy = { ...original, c: 3 }; // copy => { a: 1, b: 2, c: 3 }

const { a, ...noA } = copy; // noA => { b: 2, c: 3 }
```

## <a name="array">数组</a>
- 使用字面量语法
```js
// bad
const items = new Array();

// good
const items = [];
```

- 使用 `push` 方法, 而不是直接对数组进行赋值
```js
const someStack = [];

// bad
someStack[someStack.length] = 'abracadabra';

// good
someStack.push('abracadabra');
```

- 使用 spread 操作符 `...` 复制数组
```js
// bad
const len = items.length;
const itemsCopy = [];
let i;

for (i = 0; i < len; i += 1) {
  itemsCopy[i] = items[i];
}

// good
const itemsCopy = [...items];
```

- 转换一个 array-like 对象成数组, 使用 `...`
```js
const foo = document.querySelectorAll('.foo');

// good
const nodes = Array.from(foo);

// best
const nodes = [...foo];
```

## <a name=""></a>
