## Custom Layouts

### Description
A custom layout can be provided by extending the existing config in your app module:
```typescript
import {
  MdKeyboardModule,
  MD_KEYBOARD_LAYOUTS,
  IKeyboardLayouts,
  keyboardLayouts
} from '@ngx-material-keyboard/core';

const customKeyboardLayouts: IKeyboardLayouts = keyboardLayouts;
customKeyboardLayouts.numpad = {
  'name': 'Numpad', 'keys': [
    [['1', '1'], ['2', '2'], ['3', '3']],
    [['4', '4'], ['5', '5'], ['6', '6']],
    [['7', '7'], ['8', '8'], ['9', '9']],
    [['Bksp', 'Bksp'], ['0', '0'], ['Enter', 'Enter']]
  ]
};
```

Then the custom config can be provided in the app module.
```typescript
@NgModule({
  imports: [
    MdKeyboardModule
  ],
  providers: [
    { provide: MD_KEYBOARD_LAYOUTS, useValue: customKeyboardLayouts }
  ]
})
export class AppModule {}
```

### Demo
Have a look at this [Plunker](https://embed.plnkr.co/VcisYE/).