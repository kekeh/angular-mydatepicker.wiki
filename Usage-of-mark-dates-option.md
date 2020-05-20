```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker">
```

```ts
import {IAngularMyDpOptions} from 'angular-mydatepicker';

export class MyApp {

    myDatePickerOptions: IAngularMyDpOptions = {
        stylesData: {
            styles: `
                .yogaDays {
                    background-color: yellow;
                }
                .karateDays {
                    background-color: green;
                } 
                .yogaAndKarateDays {
                    background: repeating-linear-gradient(-45deg, #ccc 7px, #ccc 8px, 
                                   transparent 7px, transparent 14px);
                } 
            `
        },
        markDates: [
        {
            // yoga dates - set background color of td element
            dates: [{day: 1, month: 1, year: 2020}, {day: 5, month: 1, year: 2020}],
            styleClass: 'yogaDates'
        },
        {
            // karate dates - set background color of td element
            dates: [{day: 2, month: 1, year: 2020}, {day: 4, month: 1, year: 2020}],
            styleClass: 'karateDates'
        },
        {
            // yoga and karate dates - show red triangle and set background
            color: 'red',
            dates: [{day: 3, month: 1, year: 2020}],
            styleClass: 'yogaAndKarateDays'
        }]
        // other options here
    }

    constructor() {}
}
```