和 annotator-imgselect 不同， annotorious 不依賴 jQuery ，而是使用 [Closure Library][closure-library] ，並靠 plovr （需要 Java ）打包。

annotorious 的 wiki 頁面除了[介紹這些工具][developers]，還有列出[專案架構][project-layout]。

[closure-library]: https://github.com/google/closure-library
[developers]: https://github.com/annotorious/annotorious/wiki/Developers
[project-layout]: https://github.com/annotorious/annotorious/wiki/Project-Layout

比較特別的是，選取時的框框交給 [RectDragSelector][rect_drag_selector] 負責，而 selector 可以被 [plugin][fancybox] 換掉（在
 plugin 中呼叫 `annotator.setCurrentSelector`）。

[rect_drag_selector]: https://github.com/annotorious/annotorious/blob/master/src/selection/rect_drag_selector.js
[fancybox]: http://annotorious.github.io/latest/anno-fancybox.min.js

[Annotation][annotatiton] 的結構大概是：

```javascript
type Shape
  = Point
  | Rectangle
  | Polygon

type Annotation = {
  src: string,
  text: string,
  shapes = Shape[]
}
```

[annotation]: https://github.com/annotorious/annotorious/blob/master/src/annotation.js