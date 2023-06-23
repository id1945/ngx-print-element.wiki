- Display links

```css
@media print {
    a::after {
        content: ' (' attr(href) ') ';
    }
}
```

```html
<!-- Normal mode -->
<a href="https://getfrontend.tips">Front-End Tips</a>

<!-- Print mode -->
<a href="https://getfrontend.tips">Front-End Tips (https://getfrontend.tips)</a>
```