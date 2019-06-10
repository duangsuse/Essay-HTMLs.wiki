[In reply to duangsuse::Echo]
#html #frontend duangsuse 想顺便学习一下 HTML/CSS 🤔 

```html
<html>
<head>
  <meta charset="utf8" />
  <title>Title</title>
  <link rel="stylesheet" href="main.css" />
  <style src=""></style>
</head>
<body>
  <div class="container">
    <h1>Title 1</h1>
    <h1><pre>Code</pre></h1>
    <h2 class="green" onclick="document.location=....">» Enter «</h1>
    <a style="color: green" href="...">» Enter «</a>
  </div>
</body>
</html>
```

刚才居然连 `charset` 都忘记指定了...


然后 CSS：

`selector {, selector} '{' { rules } '}'`

其中使用了 .class CSS 类 selector 和 tagName selector, 以及 nesting selector

Rules 就是 rule 们

`key: value ['!' important];`

value 可能是 string 或者 enum 或者 array 或者 int 或者 percentage 或者 color 或者 dimen

使用了这些 CSS property:

`width: percentage`
`height: percentage`
`padding: dimen`
`margin: dimen`

这是盒模型布局基础，padding 和 margin 也可以加 '-' `start | end | top | bottom`

`display: enum`

在 body {...} 里取值 table，这是[盒模型渲染模式](https://developer.mozilla.org/en-US/docs/Web/CSS/display)

`color: color`

然后是 font 调整

`font-weight: int`
`font-size: dimen`
`font-family: array`

font-family 是正序排列可选的 fallback font name array

然后是 align

`text-align: enum`
`vertical-align: enum`

对齐

`text-decoration: enum`
`white-space: enum`

border

`border-radius: dimen`
`background: drawable`


看几个有意义的 rule

`pre, code {`
  `border-radius: 15px;`
  `background: rgba(0,0,0, 0.05);`
  `color: #FFFFFFAF;`
  `padding: 15px;`
  `white-space: pre-wrap;`
`}`

`.content a { text-decoration: none; }`

`body { display: table; }`
`.container { display: table-cell; vertical-align: center; text-align: center; }`
`.content { display: inline-block; text-align: center; font-size: 18px; }`

padding 就是 content 和 border 之间的距离，是 dimen。

## W3School

- [CSS Layout](https://www.w3schools.com/css/css_align.asp)