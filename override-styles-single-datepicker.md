```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker">
```

```ts
import {IAngularMyDpOptions} from 'angular-mydatepicker';

export class MyApp {

    myDatePickerOptions: IAngularMyDpOptions = {
        stylesData:
        {
            styles: `
                .myDpIconLeftArrow,
                .myDpIconRightArrow {
                    color: red;
                }  
            `
        }
        // other options here
    }

    constructor() {}
}
```