Put your CSS to the __stylesData__ option like below.

This color theme is in action [here](https://kekeh.github.io/angular-mydatepicker/). Select the __Override styles (changes color of some elements)__ option on the page and open the calendar.

```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker">
```

```ts
import {IAngularMyDpOptions} from 'angular-mydatepicker';

export class MyApp {
    myDatePickerOptions: IAngularMyDpOptions = {
      stylesData: {
        selector: 'dp1',
        styles: `
        .dp1 .myDpIconLeftArrow,
        .dp1 .myDpIconRightArrow,
        .dp1 .myDpHeaderBtn {
            color: #3855c1;
        }
        .dp1 .myDpHeaderBtn:focus,
        .dp1 .myDpMonthLabel:focus,
        .dp1 .myDpYearLabel:focus {
            color: #66afe9;
        }
        .dp1 .myDpCurrMonth,
        .dp1 .myDpMonthcell,
        .dp1 .myDpYearcell {
            color: #3855c1;
        }
        .dp1 .myDpPrevMonth,
        .dp1 .myDpNextMonth {
            color: #5f9ea0;
        }
        .dp1 .myDpWeekDayTitle {
            background-color: #5289ec;
            color: #ffffff;
        }
        .dp1 .myDpHeaderBtnEnabled:hover,
        .dp1 .myDpMonthLabel:hover,
        .dp1 .myDpYearLabel:hover {
            color: #add8e6;
        }
        .dp1 .myDpMarkCurrDay, 
        .dp1 .myDpMarkCurrMonth, 
        .dp1 .myDpMarkCurrYear {
            border-bottom: 2px solid #3855c1;
        }
        .dp1 .myDpDisabled {
            color: #999;
        }
        .dp1 .myDpHighlight {
            color: #cd5c5c;
        }
        .dp1 .myDpTableSingleDay:hover, 
        .dp1 .myDpTableSingleMonth:hover, 
        .dp1 .myDpTableSingleYear:hover {
            background-color: #add8e6;
        }
        // add more styles here
      `
      }
        // other options here
    }

    constructor() {}
}
```
This color theme is in action [here](https://kekeh.github.io/angular-mydatepicker/). Select the __Override styles (changes color of some elements)__ option and open the calendar.

