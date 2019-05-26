```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker" [locale]="locale">
```

```ts
import {IAngularMyDpOptions} from 'angular-mydatepicker';

export class MyApp {
    myDatePickerOptions: IAngularMyDpOptions = {
        // options here...
    }

    // set default locale 'ja'
    locale: string = 'ja';

    constructor() {}

    changeLocaleDynamically(): void {
        this.locale = 'ru';
    }
}
```