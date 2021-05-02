## Change layout of the page

Depending whether your is starting/ending with your wizard or in the middle of using it, it's important to show more or less graphics. `WizardPage` contains a `PageParts` property which can be used to configure what is being shown to the user.

| `PageParts.Sidebar` | `PageParts.Header` | `PageParts.None` |
| - | - | - |
| ![](https://crafti.neko.bar/github/sidebar.png) | ![](https://crafti.neko.bar/github/header.png) | ![](https://crafti.neko.bar/github/default.png) |

## Add header text

When using `PageParts.Header` the `WizardForm` adds a white bar at the top, showing a small icon (often the smaller boxed icon from the sidebar, in context of official Microsoft images) and title text, optionally even a description/subtitle.

![](https://crafti.neko.bar/github/header-properties.png)

## Apply graphics globally

Contrary how graphics can be added per page, `WizardForm` contains `DefaultHeaderImage` and `DefaultSidebarImage` properties. These will be applied to each page, unless there has been another `Image` provided (i.e. overwritten).

```cs
[STAThread]
private static void Main()
{
    Application.EnableVisualStyles();
    Application.SetCompatibleTextRenderingDefault(false);

    var wizard = WizardForm.FromList(new WizardPage[]
    {
        new StartPage(),
        new FirstPage(),
        new SecondPage(),
    });
    
    // Specify the image used in sidebars here
    wizard.DefaultSidebarImage = Properties.Resources.sidebar;
    
    // Specify the image used in headers here
    wizard.DefaultHeaderImage = Properties.Resources.head;

    Application.Run(wizard);
}
```

## Apply graphics per-page

Each page has a `HeaderImage` and `SidebarImage` property, which can be used to set the graphics seen in the sidebar or header of the page.
Those properties can be accessed in the designer under the Appearance category.

![](https://crafti.neko.bar/github/perpage.png#1)