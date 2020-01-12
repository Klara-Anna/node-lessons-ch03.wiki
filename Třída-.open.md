Aparently třída `.open` je součástí bootstrapu v3.3.5, který zde používají. Jen se to nechová, jak má, protože podmenu vyjede již při pouhém najetí kurzoru myši, tedy `hover`.

```css
.open>.dropdown-menu {
    display: block;
}
```

Aha, tak to pak mají tady OK. 
