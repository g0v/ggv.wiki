[annotator-imgselect][annotator-imgselect] 結合 [imgAreaSelect][imgAreaSelect] 與 [Annotator][Annotator] ，靠 imgAreaSelect 產生選取範圍，借用 Annotator 的 Adder 等 UI 元件，繪出圖像上的 annotation 。

annotator-imgselect 採 Apache 授權，imgAreaSelect 採 MIT 和 GPL 雙授權。

生出來的 annotation 長這樣：

```
{
  id: 0,
  image_selection: {
    w: "19.40%",
    h: "23.94%",
    x: "38.40%",
    y: "2.87%",
    src: "images/OSH14.jpg",
    uri: "http://localhost:5000/demo/images/OSH14.jpg"
  },
  quote: "",
  ranges: [],
  text: "foobar"
}
```

overlay 是用 HTML + CSS 做的，沒用到 `Canvas` 。選出來的區域雖不是以 Fragment Selector 要求的 [Media Fragments URI][media-frags] 表示，但結構簡單。若要轉換，我猜只有考慮到 CSS 縮放後，從百分比算回像素會有點繁瑣。

若未來以 React 或 Vue 製作自己的 annotation 介面，我想時間會花在將元件的 life cycle 與 annotator, imgAreaSelect 的事件搭配起來。

[annotator-imgselect]: https://github.com/emory-lits-labs/annotator-imgselect
[imgAreaSelect]: http://odyniec.net/projects/imgareaselect/
[Annotator]: http://annotatorjs.org/
[media-frags]: https://www.w3.org/TR/media-frags/