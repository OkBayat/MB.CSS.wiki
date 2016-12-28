# MB.CSS Dropdown

## MB.CSS Dropdown Classes
W3.CSS provides the following dropdown classes:

| Class               | Defines                           |
| ------------------- | --------------------------------- |
| mb-dropdown-hover   | A hoverable dropdown element      |
| mb-dropdown-content | The dropdown part to be displayed |
| mb-dropdown-click   | A clickable dropdown element      |

## Dropdown Elements
The **_mb-dropdown-hover_** class defines a hoverable dropdown element.  
The **_mb-dropdown-content_** class defines the dropdown content to be displayed.

```html
<div class="mb-dropdown-hover">
  <div class="mb-h-30">Hover Over Me!</div>
  <div class="mb-dropdown-content mb-t-30">
    <a href="#">Link 1</a>
    <a href="#">Link 2</a>
    <a href="#">Link 3</a>
    <hr class="tp-sh-b tp-bo-1"/>
    <a href="#">Link 4</a>
  </div>
</div>
```

## Clickable Dropdowns
The **_mb-dropdown-click_** class creates a clickable dropdown element.  
With this class, the dropdown is opened by JavaScript:

```html
<!-- Example from use width AngularJs 1 -->
<div class="mb-dropdown-click">
  <div class="mb-bu-0 mb-h-50"
       ng-class="{active: isCurrentContainerBar('setting')}"
       ng-click="openContainerBar('setting',$event)">
    <div class"myIcon"></div>
  </div>
  <div container-setting
       class="mb-dropdown-content mb-t-50"
       ng-class="{'open': isCurrentContainerBar('setting')}"
       ng-click="$event.stopPropagation()">
  </div>
</div>
<!-- container-setting Directive -->
<div class="tp-bu-4" ng-repeat="x in template.tem" ng-click="changeTemplate(x)">
  <div class="tp-w-20 tp-h-20 tp-bo tp-bo-4"
       style="margin-top: 7px;"
       ng-style="{'background-color': 'var(--tp-'+ x +'-them)'}"></div>
    <span class="tp-pa-rl-10" ng-cloak>{{::x + 'Theme' | translate}}</span>
</div>
<hr class="tp-sh-b tp-bo-1"/>
<div class="tp-bu-4 tp-fl-sp-be">
  <span class="tp-etc">نمایش زبانه ویجت ها</span>
  <div class="tp-w-10"></div>
  <div tp-switch style="margin-top: 8px" direction="{{template.direction}}"></div>
</div>
```

