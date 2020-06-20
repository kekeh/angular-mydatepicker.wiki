```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker">
```

```ts
import {IAngularMyDpOptions, IMyDisabledDates, IMyDate} from 'angular-mydatepicker';

export class MyApp {

    // use own styles
    disableWithOwnStyle: boolean = true;

    myDatePickerOptions: IAngularMyDpOptions = {
        stylesData: {
            selector: 'dp1',
            styles: this.getDisableOwnStyles()
        },
        disableDates: []
        // other options here
    }

    constructor() {}

    disableDates(): void {
      // calling this method disable dates
      let copy: IAngularMyDpOptions = this.getCopyOfOptions();
      copy.disableDates = this.disableWithOwnStyle ? 
                        this.getDisableWithOwnStyleDates() 
                          : 
                        this.getDisableWithDefaultStyleDates();
      this.myDatePickerOptions = copy;
    }

    // CSS styles
    getDisableOwnStyles(): string {
       return `
         .dp1 .disabledDatesRed {
            background: repeating-linear-gradient(-45deg, red 7px, #ccc 8px, 
                    transparent 7px, transparent 14px);
          }

         .dp1 .disabledDatesBlue {
            background: repeating-linear-gradient(-45deg, blue 7px, #ccc 8px, 
                    transparent 7px, transparent 14px);
          }
       `;
    }

    // own style dates (10.6.2020 - 15.6.2020)
    getDisableWithOwnStyleDates(): Array<IMyDisabledDates> {
      return [
            {dates: [
                      {year: 2020, month: 6, day: 10},
                      {year: 2020, month: 6, day: 11},
                      {year: 2020, month: 6, day: 15},
                    ], styleClass: 'disabledDatesRed'},
            {dates: [
                      {year: 2020, month: 6, day: 12},
                      {year: 2020, month: 6, day: 13},
                      {year: 2020, month: 6, day: 14},
                    ], styleClass: 'disabledDatesBlue'}
           ];
    }

    // default style dates (10.6.2020 - 15.6.2020)
    getDisableWithDefaultStyleDates(): Array<IMyDate> {
      return [{year: 2020, month: 6, day: 10},
              {year: 2020, month: 6, day: 11},
              {year: 2020, month: 6, day: 12},
              {year: 2020, month: 6, day: 13},
              {year: 2020, month: 6, day: 14},
              {year: 2020, month: 6, day: 15}
             ];
    }

    getCopyOfOptions(): IAngularMyDpOptions {
        return JSON.parse(JSON.stringify(this.myDatePickerOptions));
    }

}
```
#### Above options on calendar
![](https://github.com/kekeh/angular-mydatepicker/blob/gh-pages/.images/disableDates.png)

