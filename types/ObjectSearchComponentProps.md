# ObjectSearchComponentProps


Props for the ObjectSearchComponent.


## Definition

```tsx
interface ObjectSearchComponentProps {
    /**
     * Header text or component for the search component.
     * @example "Assets"
     */
    title?: string | ReactNode;

    /**
     * What the list tells the page context (see usePageContext): by default the list's name, the search,
     * the filters and the first 10 rows shown, as CSV with the shown columns.
     * `false` adds nothing. A function returns your own entry from the search state and the rows shown.
     * @example (details, rows) => ({ label: `Work orders · ${details.total}`, text: rows.slice(0, 10).map(r => `${r.ID}: ${r.Status}`).join('\n') })
     */
    pageContext?: false | ((details: ObjectSearchDetailsResponse, rows: RowData[]) => PageContextEntry);

    /**
     * Configuration for the filter panel.
     */
    filters?: FilterConfig;

    /**
     * Configuration for custom and default views.
     */
    views?: ViewsConfig;

    /**
     * Data source for the table, either a static array or a function for dynamic fetching with pagination and search.
     * @example
     * [
     *   { id: 1, name: 'Chiller 01', status: 'Running', location: 'Level 1' },
     *   { id: 2, name: 'Chiller 02', status: 'Stopped', location: 'Level 1' },
     *   { id: 3, name: 'AHU 01', status: 'Running', location: 'Level 2' },
     *   { id: 4, name: 'AHU 02', status: 'Fault', location: 'Level 2' },
     *   { id: 5, name: 'Pump 01', status: 'Running', location: 'Basement' },
     *   { id: 6, name: 'Pump 02', status: 'Running', location: 'Basement' },
     *   { id: 7, name: 'Boiler 01', status: 'Stopped', location: 'Roof' },
     * ]
     */
    data: RowData[] | ((page: number, pageSize: number, query?: string, filters?: Filters, sort?: Sort) => Promise<{ items: RowData[] }>);

    /**
     * Column definitions for the table.
     * @example
     * [
     *   { id: 'name', label: 'Name' },
     *   { id: 'status', label: 'Status' },
     *   { id: 'location', label: 'Location' },
     * ]
     */
    columns: OSCColumn[];

    /**
     * Configuration for predefined action columns like Edit, Delete, and Select.
     */
    defaultActionColumns?: DefaultActionColumnsConfig;

    /**
     * Number of items to display per page.
     * @example 5
     */
    pageSize: number;

    /**
     * Total number of items, or a function to fetch this count dynamically.
     * @example 7
     */
    total: number | ((query?: string, filters?: Filters) => Promise<number>);

    /**
     * Indicates if data is loading, showing a loading spinner if true.
     */
    loading?: boolean;

    /**
     * Message or component to display when no items are found.
     */
    noItemsMessage?: string | ReactNode;

    /**
     * Minimum width for all cells in pixels.
     */
    minCellWidth?: number;

    /**
     * Callback triggered when a row is clicked. Overrides details panel if defined.
     */
    onClickRow?: (e: MouseEvent<HTMLDivElement>, item: any) => void;

    /**
     * Configuration for the expandable details panel. Ignored if onClickRow is defined.
     */
    detailsPanel?: DefaultDetailsPanelProps | CustomDetailsPanelProps;

    /**
     * Phones: the one column each row shows as, such as a collapsed `InfoCard`.
     * Use it on lists without a details panel. Ignored on larger screens.
     * Default: the details panel's `columns`, else a card built from the columns.
     */
    cardColumn?: OSCColumn;

    /**
     * Field in row data used as a unique identifier for each row.
     * @example "id"
     */
    idField: string;

    /**
     * Optional field in row data whose value is appended to the URL as the `objectName` param
     * (or the custom name from `urlParams.name`) when a row is selected, and removed on close.
     * Useful when the details panel needs both the ID and a human-readable name for data fetching.
     * @example "name"
     */
    nameField?: string;

    /**
     * Optional field in row data whose value is appended to the URL as the `objectType` param
     * (or the custom name from `urlParams.type`) when a row is selected, and removed on close.
     */
    typeField?: string;

    /**
     * Custom action buttons or components for the header area.
     */
    actionButtons?: ReactNode;

    /**
     * Custom action buttons for bulk actions when rows are selected.
     */
    bulkActionButtons?: ReactNode;

    /**
     * Array of currently selected row data objects.
     */
    selected?: RowData[];

    /**
     * Callback triggered when row selection changes.
     */
    onSelect?: (selected: RowData[]) => void;

    /**
     * Custom renderer for nested child rows.
     */
    renderChildren?: (childRows: RowData[], rowProps: TableRowBasicProps) => ReactNode;

    /**
     * Optional custom cell renderer. When provided, replaces the default TableCell output for every
     * data cell. Use this to add inline editing or custom display logic per cell.
     */
    renderCell?: (row: RowData, column: ExtendedOSCColumn) => ReactNode;

    /**
     * Content to render in the summary area between the header and table.
     */
    summaryContent?: ReactNode;

    /**
     * Configuration for the search box, including fields for text search if data is a static array.
     * @example { enable: true, fields: ['name', 'location'] }
     */
    search?: {
        /**
         * Enables the search box.
         */
        enable: boolean;

        /**
         * Fields in the data to use for text search (required for static data arrays).
         */
        fields?: string[];

        /**
         * If true, collapses the search box by default.
         */
        collapsed?: boolean;
    };

    /**
     * Width of the list when the details panel is open. Accepts percentage string or pixels (15%-75%). Defaults to '25%'.
     */
    collapsedWidth?: string | number;

    /**
     * If true, appends view state to the URL for navigation.
     */
    appendToURL?: boolean;

    /**
     * URL params to remove when a new row is selected. Useful for clearing
     * sub-panel state (e.g. method, editMethod) when the parent row changes.
     */
    clearParamsOnSelect?: string[];

    /**
     * Allow users to change page size via dropdown (default: true)
     */
    allowPageSizeChange?: boolean;

    /**
     * Show a refresh button before the page count to reload the current page (default: true).
     * Shown only when `data` is a function or an advanced query is active.
     */
    allowRefresh?: boolean;

    /**
     * Custom URL parameter names for this component instance. Useful for nested components to avoid param conflicts.
     */
    urlParams?: URLParamConfig;

    /** custom classname */
    className?: string

    /**
     * Fired whenever the filter panel opens or closes. Use this to pause auto-refresh
     * while the user is editing filters.
     */
    onFilterPanelToggle?: (isOpen: boolean) => void;

    /**
     * How rows show: 'list' (the table, default) or 'cards' (a grid of same-size cards).
     * A saved view's own choice wins.
     */
    display?: 'list' | 'cards';

    /**
     * The ways users can switch between. With both, a List / Cards toggle shows before the
     * refresh button (phones: in More), and the choice is saved with the view.
     * @example ['list', 'cards']
     */
    displayModes?: ('list' | 'cards')[];

    /**
     * How the next page loads: 'pagination' (previous / next, default) or 'infinite'
     * (the next page loads when the user scrolls near the end; `data` is called the same way,
     * page 1, 2, 3…).
     */
    paging?: 'pagination' | 'infinite';

    /**
     * Hide the column header row. It also hides by itself over a single column with no label (a
     * list drawn by one `renderColumn`), and on phones over the compact list column.
     */
    hideHeader?: boolean;

    /**
     * Hide the paging control (pages, page size and the "x of y" count). Refresh still shows when
     * `allowRefresh` allows it. The search / paging row is left out when nothing is left in it.
     */
    hidePaging?: boolean;

    /**
     * Card mode: which row fields go on the card (title, description, image or icon, chips,
     * badge), and its smallest width and shape.
     * @example { title: 'Name', description: 'Location', image: 'ImageUrl', chips: 'Tags', minWidth: '13rem', aspect: '3 / 4' }
     */
    card?: OSCCardConfig;

    /**
     * Card mode: draw each card yourself (use ObjectCard to keep the look). Wins over `card`.
     */
    renderCard?: (row: RowData, state: OSCCardState) => ReactNode;
}
```

## Usage

```tsx
import { ObjectSearchComponentProps } from 'uxp/components';
```

## Related Types

- [ObjectSearchDetailsResponse](../types/ObjectSearchDetailsResponse.md)
- [View](../types/View.md)
- [CustomViewConfigs](../types/CustomViewConfigs.md)
- [Filters](../types/Filters.md)
- [SimpleFilter](../types/SimpleFilter.md)
- [Sort](../types/Sort.md)
- [SortOrder](../types/SortOrder.md)
- [AdvancedFilterState](../types/AdvancedFilterState.md)
- [RowData](../types/RowData.md)
- [PageContextEntry](../types/PageContextEntry.md)
- [FilterConfig](../types/FilterConfig.md)
- [FormSectionProps](../types/FormSectionProps.md)
- [SubSectionProps](../types/SubSectionProps.md)
- [DynamicFormFieldProps](../types/DynamicFormFieldProps.md)
- [FormValue](../types/FormValue.md)
- [IFormData](../types/IFormData.md)
- [SearchModalConfig](../types/SearchModalConfig.md)
- [ForwardedObjectSearchProps](../types/ForwardedObjectSearchProps.md)
- [CustomValidateResponse](../types/CustomValidateResponse.md)
- [FilterCustomRender](../types/FilterCustomRender.md)
- [InlineFilterSpec](../types/InlineFilterSpec.md)
- [ViewsConfig](../types/ViewsConfig.md)
- [OSCColumn](../types/OSCColumn.md)
- [Column](../types/Column.md)
- [ExportColumnFormatter](../types/ExportColumnFormatter.md)
- [DefaultActionColumnsConfig](../types/DefaultActionColumnsConfig.md)
- [BaseProps](../types/BaseProps.md)
- [Action](../types/Action.md)
- [BaseAction](../types/BaseAction.md)
- [ActionWithChildren](../types/ActionWithChildren.md)
- [DefaultDetailsPanelProps](../types/DefaultDetailsPanelProps.md)
- [ObjectDetailsPanelBaseProps](../types/ObjectDetailsPanelBaseProps.md)
- [DetailsContent](../types/DetailsContent.md)
- [ObjectDetailsPanelHeaderProps](../types/ObjectDetailsPanelHeaderProps.md)
- [BreadcrumbItem](../types/BreadcrumbItem.md)
- [AnalyticsCardProps](../types/AnalyticsCardProps.md)
- [AccessControl](../types/AccessControl.md)
- [DetailsPanelTab](../types/DetailsPanelTab.md)
- [ToolbarItem](../types/ToolbarItem.md)
- [ObjectInfoCardProps](../types/ObjectInfoCardProps.md)
- [ObjectField](../types/ObjectField.md)
- [AdditionaDetails](../types/AdditionaDetails.md)
- [Tab](../types/Tab.md)
- [BaseDetailsPanelConfig](../types/BaseDetailsPanelConfig.md)
- [CustomDetailsPanelProps](../types/CustomDetailsPanelProps.md)
- [TableRowBasicProps](../types/TableRowBasicProps.md)
- [ExtendedColumn](../types/ExtendedColumn.md)
- [EditableRowConfig](../types/EditableRowConfig.md)
- [ExtendedOSCColumn](../types/ExtendedOSCColumn.md)
- [URLParamConfig](../types/URLParamConfig.md)
- [OSCCardConfig](../types/OSCCardConfig.md)
- [OSCCardField](../types/OSCCardField.md)
- [ObjectCardBadge](../types/ObjectCardBadge.md)
- [ChipVariant](../types/ChipVariant.md)
- [OSCCardState](../types/OSCCardState.md)

