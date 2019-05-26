```html
<input angular-mydatepicker name="mydate" [(ngModel)]="model" 
    [options]="myOptions" #dp="angular-mydatepicker"/>
<div>
    <!-- call the openCalendar() function -->
    <button type="button" (click)="dp.openCalendar()">Open</button>

    <!-- call the closeCalendar() function -->
    <button type="button" (click)="dp.closeCalendar()">Close</button>

    <!-- call the toggleCalendar() function -->
    <button type="button" (click)="dp.toggleCalendar()">Toggle</button>

    <!-- call the clearDate() function -->
    <button type="button" (click)="dp.clearDate()">Clear</button>
</div>
```

```ts
import {IAngularMyDpOptions, IMyDateModel} from 'angular-mydatepicker';

export class MyApp {
    myDatePickerOptions: IAngularMyDpOptions = {
        // options here...
    }

    model: IMyDateModel = null;

    constructor() {}
}
```