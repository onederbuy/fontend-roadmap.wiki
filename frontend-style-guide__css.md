# 前端CSS编写规范

## 导航
- [基本格式](#formatting)
- [注释](#comment)
- [OOCSS and BEM](#oocss-and-bem)
- [JavaScript 钩子](#js-hook)
- [border](#border)

- [](#)

## <a name="formatting">基本格式</a>

- 行尾换行符
`\r\n`

- 缩进使用 **2** 个空格
```css
.avatar {
  border-radius: 50%;
  border: 2px solid white;
}
```

- 不使用 ID 选择器
```css
/* bad */
#lol-no {
  // ...
}
```

- 一个规则声明有多个选择器, 每个选择器单独占一行
```css
.one,
.selector,
.per-line {
  // ...
}
```

- `}` 放在新一行.

- 编写样式属性的时候, `:` 后面加一个空格.

- CSS规则声明之间添加一个空行

- `{` 前面加一个空格

## <a name="comment">注释</a>
- 使用了 `z-index` 要写明注释
- 使用了浏览器的 hack 要写明注释

## <a name="oocss-and-bem">OOCSS and BEM</a>
推荐使用 BEM 的变形, 以及大驼峰"block"
例子:
```js
// ListingCard.jsx
function ListingCard() {
  return (
    <article class="ListingCard ListingCard--featured">

      <h1 class="ListingCard__title">Adorable 2BR in the sunny Mission</h1>

      <div class="ListingCard__content">
        <p>Vestibulum id ligula porta felis euismod semper.</p>
      </div>

    </article>
  );
}
```
- `.ListingCard` 作为一个"block", 代表高阶组件
- `.ListingCard__title` 代表 `.ListingCard` 的后代, 共同组成高阶组件
- `.ListingCard--featured` 作为这个高阶组件的修饰符

## <a name="js-hook">JavaScript 钩子</a>
避免在 CSS 和 JavaScript 中使用相同的 CSS类明
对于 JavaScript 钩子, 推荐使用特点的类名, 比如:
```html
<button class="btn btn-primary js-request-to-book">Request to Book</button>
```

## <a name="border">border</a>
如果元素没有border, 使用 `0`, 而不是 `none`

## <a name=""></a>