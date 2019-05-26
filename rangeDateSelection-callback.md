```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker" (rangeDateSelection)="onRangeDateSelection($event)"/>
```

```ts
import {IAngularMyDpOptions, IMyRangeDateSelection} from 'angular-mydatepicker';

export class MyApp {
    myDatePickerOptions: IAngularMyDpOptions = {
        dateRange: true
        // other options here...
    }

    constructor() {}

    onRangeDateSelection(event: IMyRangeDateSelection): void {
        console.log('onRangeDateSelection(): event: ', event);
    }
}
```