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
import {AngularMyDatePickerDirective, 
        IAngularMyDpOptions, 
        IMyDateModel} from 'angular-mydatepicker';

export class MyApp {
    @ViewChild('dp') mydp: AngularMyDatePickerDirective;

    myDatePickerOptions: IAngularMyDpOptions = {
        // options here...
    }

    model: IMyDateModel = null;

    constructor() {}

    // call function of the directive from code
    clearDate(): void {
        this.mydp.clearDate();
    }
}
```