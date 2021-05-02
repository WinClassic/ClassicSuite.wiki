1. Reference `Craftplacer.ClassicSuite.Wizards` in your project
2. Create a new `UserControl`
3. View the control's code by pressing F7, or right-clicking and selecting "View Code"
4. Change the base type from `UserControl` to `WizardPage`.
```diff
- public partial class MyCoolPage : UserControl
+ public partial class MyCoolPage : WizardPage
```
5. Start adding controls to the page.

