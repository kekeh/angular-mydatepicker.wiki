This example shows on how to use datepicker in __inline__ mode.
```html
<!-- set input type to hidden it is not visible in inline mode -->
<div class="input-box-container">
  <input type="hidden" name="mydate" angular-mydatepicker 
    [(ngModel)]="model" [options]="myDpOptions" 
    #dp="angular-mydatepicker"/>
</div>
```

```ts
import {IAngularMyDpOptions, IMyDateModel} from 'angular-mydatepicker';
// other imports are here...

export class MyTestApp {
  myDpOptions: IAngularMyDpOptions = {
    inline: true,
    dateRange: false,
    dateFormat: 'dd.mm.yyyy'
    // other options are here...
  };

  model: IMyDateModel = null;

  constructor() { }
}
```