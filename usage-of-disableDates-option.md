```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker">
```

```ts
import {IAngularMyDpOptions, IMyDisabledDates, IMyDate} from 'angular-mydatepicker';

export class MyApp {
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

    getDisableOwnStyles(): string {
      return `
        .dp1 .disabledDates {
          background: repeating-linear-gradient(-45deg, red 7px, #ccc 8px, 
                        transparent 7px, transparent 14px);
        }
      `;
    }

    getDisableWithOwnStyleDates(): Array<IMyDisabledDates> {
      return [{dates: [
                           {year: 2020, month: 5, day: 10},
                           {year: 2020, month: 5, day: 11},
                           {year: 2020, month: 5, day: 15},
                      ], styleClass: 'disabledDates'}
             ];
    }

    getDisableWithDefaultStyleDates(): Array<IMyDate> {
      return [{year: 2020, month: 5, day: 10},
              {year: 2020, month: 5, day: 11},
              {year: 2020, month: 5, day: 15}
             ];
    }

    getCopyOfOptions(): IAngularMyDpOptions {
        return JSON.parse(JSON.stringify(this.myDatePickerOptions));
    }

}
```
