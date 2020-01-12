Aparently třída `.open` je součástí bootstrapu v3.3.5, který zde používají. Jen se to nechová, jak má, protože podmenu vyjede již při pouhém najetí kurzoru myši, tedy `hover`.

```css
.open>.dropdown-menu {
    display: block;
}
```
Tady bude javascript:

```javascript
	// djp Sticky Mobile Navigation   
	$(window).scroll(function(){
		var stickyBorder = $('#menu').offset(),
		position = $(window).scrollTop();
		
		if(position>=stickyBorder.top){
          if (!$('#menu').parent().hasClass('sticky')) {
            $('#menu').parent().addClass('sticky');
          }
		} else {
          if ($('#menu').parent().hasClass('sticky')) {
            $('#menu').parent().removeClass('sticky');
          }
		}
	});
```

Aha, tak to pak mají tady OK. 
