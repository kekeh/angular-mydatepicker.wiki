```html
<input angular-mydatepicker name="mydate" [(ngModel)]="model" 
    [options]="myOptions" #dp="angular-mydatepicker"/>
<div>
    <button type="button" (click)="dp.openCalendar()">Open</button>
    <button type="button" (click)="dp.closeCalendar()">Close</button>
    <button type="button" (click)="dp.toggleCalendar()">Toggle</button>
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