```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker" [defaultMonth]="defaultMonth">
```

```ts
import {IAngularMyDpOptions, IMyDefaultMonth} from 'angular-mydatepicker';

export class MyApp {
    myDatePickerOptions: IAngularMyDpOptions = {
        // options here...
    }

    // set default month August of 2019
    defaultMonth: IMyDefaultMonth = {
        defMonth: '08/2019'
    };

    constructor() {}

    changeDefaultMonthDynamically(): void {
        this.defaultMonth = {
            defMonth: '09/2020'
        };
    }
}
```