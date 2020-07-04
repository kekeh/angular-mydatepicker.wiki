Put CSS to the __stylesData__ option like below. Change any style defeined [here](https://github.com/kekeh/angular-mydatepicker/blob/master/projects/angular-mydatepicker/src/lib/css/angular-mydatepicker.style.css).

Color themes:
* [grey](https://github.com/kekeh/angular-mydatepicker/wiki/color-theme-(grey))
* [blue](https://github.com/kekeh/angular-mydatepicker/wiki/color-theme-(blue))
* [green](https://github.com/kekeh/angular-mydatepicker/wiki/color-theme-(green))
* [red](https://github.com/kekeh/angular-mydatepicker/wiki/color-theme-(red))
* [yellow](https://github.com/kekeh/angular-mydatepicker/wiki/color-theme-(yellow))
* [dark](https://github.com/kekeh/angular-mydatepicker/wiki/color-theme-(dark))

Other
* [bold styles](https://github.com/kekeh/angular-mydatepicker/wiki/bold-styles)

Test above color themes [here](https://kekeh.github.io/angular-mydatepicker#options).

```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker">
```

```ts
import {IAngularMyDpOptions} from 'angular-mydatepicker';

export class MyApp {
    myDatePickerOptions: IAngularMyDpOptions = {
      selectorHeight: '300px',
      selectorWidth: '300px',
      stylesData: {
        selector: 'dp1',
        styles: `
           .dp1 .myDpHeaderBtn {
              font-size: 20px;
              font-weight: bold;
              color: #191aa5;
           }
           .dp1 .myDpWeekDayTitle {
              font-size: 16px;
              font-weight: bold;
              color: #191aa5;
           }
           .dp1 .myDpCurrMonth,
           .dp1 .myDpMonthcell,
           .dp1 .myDpYearcell {
              font-size: 18px;
              font-weight: bold;
              color: #191aa5;
           }
           .dp1 .myDpPrevMonth,
           .dp1 .myDpNextMonth {
              color: cornflowerblue;
              font-weight: bold;
           }
           .dp1 .myDpMonthNbr {
              font-size: 14px;
           }
           .dp1 .myDpMarkCurrDay,
           .dp1 .myDpMarkCurrMonth,
           .dp1 .myDpMarkCurrYear {
              border-bottom: 2px solid #191aa5;
           }
           .dp1 .myDpDisabled {
              color: #999;
           }
         `
      }
        // other options here
    }

    constructor() {}
}
```
