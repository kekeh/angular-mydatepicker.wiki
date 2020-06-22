```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker" (viewActivated)="onViewActivated($event)"/>
```

```ts
import {IAngularMyDpOptions, ActiveView} from 'angular-mydatepicker';

export class MyApp {
    myDatePickerOptions: IAngularMyDpOptions = {
        // options here...
    }

    constructor() {}

    onViewActivated(event: ActiveView) {
        console.log('onViewActivated(): event: ', event);
    }
}
```