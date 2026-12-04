# AddOnContextType


Context type for the AddOnContext, providing add-on data and utility functions.


## Definition

```tsx
interface AddOnContextType {
    /**
     * Base URL for add-on assets on the old marketplace (S3). Empty with the Marketplace app: its package images come with the widgets.
     */
    AddOnS3BaseUrl: string;

    /**
     * Add-ons in the marketplace: one per widget module, with its package.
     */
    addOns: IAddOn[];

    /**
     * Add-ons installed on this account (by the Marketplace app, or by the old add-on install without it).
     */
    installedAddOns: IInstalledAddOn[];

    /**
     * True when the Marketplace app is on this account. Without it, add-ons come from the old marketplace.
     */
    marketplaceAvailable: boolean;

    /**
     * Checks if a module belongs to a marketplace package.
     */
    isAddOn: (moduleId: string) => boolean;

    /**
     * The add-on (marketplace package) of a module, or null.
     */
    getAddOnDetails: (moduleId: string) => IAddOn | null;

    /**
     * Installed: the module is on this account. Configured: its package has no setup screen, or it was set up.
     */
    isAddOnInstalledAndConfigured: (moduleId: string) => { installed: boolean; configured: boolean };

    /**
     * The package image of a module's add-on, or null.
     */
    getThunmbNailImagePath: (moduleId: string) => string | null;

    /**
     * True when the module's installed package has a setup screen.
     */
    isConfigurationRequired: (moduleId: string) => boolean;

    /**
     * Reads the installed add-ons again (after an install or set-up).
     */
    refreshInstalledAddOns: () => Promise<void>;

    /**
     * The add-on (package) name of a widget or module, or null.
     */
    getAddOnName: (widget?: IWidget | ComponentInstance | null, moduleId?: string) => string | null;
}
```

## Usage

```tsx
import { AddOnContextType } from 'uxp/components';
```

## Related Types

- [IAddOn](../types/IAddOn.md)
- [IInstalledAddOn](../types/IInstalledAddOn.md)
- [IWidget](../types/IWidget.md)
- [IWidgetConfigs](../types/IWidgetConfigs.md)
- [ComponentConfigs](../types/ComponentConfigs.md)
- [DynamicFormFieldProps](../types/DynamicFormFieldProps.md)
- [FormValue](../types/FormValue.md)
- [IFormData](../types/IFormData.md)
- [SearchModalConfig](../types/SearchModalConfig.md)
- [ForwardedObjectSearchProps](../types/ForwardedObjectSearchProps.md)
- [CustomValidateResponse](../types/CustomValidateResponse.md)
- [FormSectionProps](../types/FormSectionProps.md)
- [SubSectionProps](../types/SubSectionProps.md)
- [ConfigPanelProps](../types/ConfigPanelProps.md)
- [ComponentPreloader](../types/ComponentPreloader.md)
- [ComponentInstance](../types/ComponentInstance.md)
- [ComponentType](../types/ComponentType.md)
- [ILayout](../types/ILayout.md)

