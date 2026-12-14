
## 2026-12-12T00:09:56+08:00 分页后回到结果开头

位置为列表工具栏和上一页、下一页事件。翻页重绘后把焦点和视口移到结果开头。

改前

```text
<div class="result-toolbar">
```

改后

```text
<div class="result-toolbar" id="result-start" tabindex="-1">
```

改前

```text
function render(){
```

改后

```text
function changePage(offset){
    page += offset;
    render();
    const start = $('result-start');
    start.focus({preventScroll:true});
    start.scrollIntoView({block:'start'});
}
function render(){
```

改前

```text
$('prev').onclick=()=>{page--;render();};$('next').onclick=()=>{page++;render();};
```

改后

```text
$('prev').onclick=()=>changePage(-1);$('next').onclick=()=>changePage(1);
```

## 2026-12-12T00:13:29+08:00 翻页后定位到新结果顶部

修改位置为分页函数。列表重绘后在下一帧计算顶部坐标，然后直接滚动网页视口。

改前

```js
    const start = $('result-start');
    start.focus({preventScroll:true});
    start.scrollIntoView({block:'start'});
```

改后

```js
    requestAnimationFrame(() => {
        const start = $('result-start');
        const top = window.scrollY + start.getBoundingClientRect().top;
        start.focus({preventScroll:true});
        window.scrollTo({top, behavior:'instant'});
    });
```
