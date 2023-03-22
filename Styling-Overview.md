# Styling Overhaul Overview

An overview of changes made to the Datastore Web App surrounding the styling overhaul.

#### Navigation

* [General Page Structure](#general-page-structure)
* [Page-Specific Content](#page-specific-content)
  * [List Pages](#list-pages)
  * [Details Pages](#details-pages)
* [New Components](#new-components)
  * [DisclosureHead](#disclosurehead)
  * [ErrorMessage](#errormessage)
  * [KeyValuePair](#keyvaluepair)
  * [Menu](#menu)
  * [PageLink](#pagelink)
  * [PageLinkSmall](#pagelinksmall)
  * [PageSizeSelector](#pagesizeselector)
  * [PageTitle](#pagetitle)
  * [Timestamp](#timestamp)
* [AG Grid](#ag-grid)
  * [Cell Renderers](#cell-renderers)
* [Tailwind](#tailwind)
  * [modern-normalize](#modern-normalize)
  * [The @apply Rule](#the-apply-rule)
  * [Cheatsheet](#cheatsheet)
* [DaisyUI](#daisyui)
* [HeadlessUI](#headlessui)
* [Heroicons](#heroicons)

## General Page Structure

I tried to make each page follow the same structure and re-use classes and components where possible. The general page structure looks like this (extra whitespace added for readability):

```
<div id="[pageName]-wrapper" className="page-wrapper">

  <div id="[pageName]-breadcrumbs" className="custom-breadcrumbs">
    ...breadcrumb content
  </div>

  <div id="[pageName]-content" className="page-content">

    <PageTitle pageName="[pageName]" />  See 'New Components' section

    ...page-specific content

  </div>
</div>
```

Each of the classes passed in the "className" attribute of each div is defined in `index.css`. The `[pageName]` parts in the above example are replaced with the page's actual name in practice (ex: `id="snapshot-list-wrapper"`, `id="snapshot-list-breadcrumbs"`). See [The @apply Rule](#The-apply-Rule) for info on how the `index.css` file is written.

* `.page-wrapper`: Grey background for the main screen. Uses a width calculation to make sure it's always as wide as the screen, minus the width of the left menu.
* `.custom-breadcrumbs`: Includes `breadcrumbs` class from [DaisyUI](#DaisyUI) as well as styling/spacing for breadcrumbs.
* `.page-content`: Not directly visible. Makes sure all items within it are vertically aligned and have a margin on either side.

## Page-Specific Content

### List Pages

Each of the list pages (`AnnotationListPage.js`, `PvListPage.js`, `SnapshotListPage.js`) have further similar structure that begins at `...page-specific content` in the above example. That structure looks like this:

```
<Disclosure defaultOpen={true}> See 'HeadlessUI' Section

  <div id="[pagename]-filter-wrapper" className="page-filter-wrapper">

    <DisclosureHead titleText="[sectionTitle]" /> See 'New Components' Section
    <Disclosure.Panel>

      <div className="my-4 border-b border-gray-300"></div>
      <div id="[pageName]-edit-panel" className="filter-edit-panel">
        <FilterEditPanel [pass variables here] />
      </div>

      <div id="[pageName]-criteria-panel" className="px-8">
        <FilterCriteriaPanel [pass variables here] />
      </div>

    </Disclosure.Panel>
  </div>
</Disclosure>

<QueryResultsPanel [pass variables here] />
```

* `.page-filter-wrapper`: White box that contains the area to set and view filters.
* `<div className="my-4 border-b border-gray-300"></div>`: The border between the head and content of the Disclosure (see [HeadlessUI](#HeadlessUI)). It is located within `<Disclosure.Panel/>` so that it doesn't impact the appearance of the disclosure while closed.
* `.filter-edit-panel`: Holds the `<FilterEditPanel/>` component and styles it correctly within the `.page-filter-wrapper` div.

#### FilterEditPanel

`FilterEditPanel` also has more complex stylings than before. All `FilterEditPanel.js` files for their respective pages should be largely structured the same and make use of the following classes: `.filter-group-wrapper`, `.filter-field-group`, `.filter-label`, `.filter-input`, `.apply-filters-button`, `.clear-filters-button`.

### Details Pages.

`SnapshotPage.js` follows a somewhat similar structure to the [list pages](#List-Pages), as it also contains a filter/search panel. `AnnotationPage.js` and `PvPage.js` are a bit simpler, as they don't have search areas and also don't include the option to show/hide content. All they have at the `...page-specific content` point is `<AnnotationDetailsPanel/>` and `<PvDetailsPanel/>` respectively.

## New Components

I created a number of new components created to group together reused styling code. In hindsight, these could likely be located in the `src/pages/common/` folder. Similar to the elements located in `common/`, they are all used in multiple places in the code base.

### DisclosureHead

The header section of any of the panels with the Expand/Collapse options. Contains the `Disclosure.Button` element to open and close the Disclosure (see [HeadlessUI](#HeadlessUI)).

#### Args

* `titleText`: The title of the panel. Ex: "Filters"

### ErrorMessage

Error section that appears when a query fails to produce a results table. Usually appears in the return of `renderQueryErrorPanel()` functions in `QueryResultsPanel.js` files.

#### Args

* `errorMsg`: The error to be printed. Ex: "Unexpected exception invoking datastore query API"

### KeyValuePair

Used to display information in the details panels of AnnotationPage, PvPage, and SnapshotPage. 

#### Args

* `index`: Effectively the key of the key value pair. But because a key property already exists for html elements, I had to name it something different. Ex: "Trigger Timestamp"
* `value`: The value associated with said key. Ex: "2022-11-09T23:14:21.410Z"

### Menu

Appears in `src/pages/Layout.js`. Appears alongside the `<Outlet />` component from react router. Outlet renders the correct page, while the `<Menu />` component always renders the same menu. 

### PageLink

A link to a page. All instances appear in `src/components/Menu.js`.

#### Args

* `data`: A list of the args. Passed this way so that we can pass an icon component to the link.
  * `data.name`: Name of the link. Ex: "Explore Snapshots"
  * `data.route`: Path to the page. Ex: "/snapshotList"
  * `data.icon`: icon component from [Heroicons](#Heroicons). Ex: `<CameraIcon className="w-6 h-6" />`

### PageLinkSmall

A link to a page, used when the page is resized to a smaller size. The same as the above PageLink, without the `data.name` argument and without a name displayed.

### PageSizeSelector

Used to select the size (number of items) of a table page. Used on any page that has an [AG Grid](#ag-grid), like `src/pages/SnapshotPage/SnapshotDataTable.js`.

#### Args

* `options`: List of options for the page size. Ex: [10, 50, 100, 500].
* `gridRef`: The AG Grid ref, defined with useRef() (see a page like `SnapshotDataTable.js` to get a better idea of this)
* `setSelected`: The method to set which page size is selected, defined with `useState()`

### PageTitle

The title of a page. Appears in most general pages (see [Page Structure](#page-structure)).

#### Args

* `pageName`: The name of the page. Ex: "Snapshot List Page"

### Timestamp

Used to print a timestamp as is or split into 2 lines. I believe this is no longer used anywhere since `TimestampCellRenderer` was added (see [Cell Renderers](#cell-renderers)).

#### Args

* `splitLines`: A boolean denoting whether or not the timestamp should be split into 2 lines, one for the date and one for the time. Ex: true
* `timestamp`: The timestamp string itself. Ex: "2022-11-09T23:14:21.410Z"

## AG Grid

Because we need to display/manipulate a lot of data in the tables, I replaced the tables with AG Grids. Documentation: https://www.ag-grid.com/react-data-grid/

AG Grids are implemented on most pages that formerly included a table, like `src/pages/SnapshotListPage/SnapshotListTable.js`

### Cell Renderers

The concept of cell renderers is worth mentioning, as it resulted in the creation of additional files located in `src/components/ag-grid/`. From the AG Grid Documentation: "By default the grid renders values into the cells as strings. If you want something more complex you use a cell renderer." Some of the cells we render include links to other pages or multiple lines of data, so we have to use cell renderers for those cells. Cell renderer documentation page: https://www.ag-grid.com/react-data-grid/cell-rendering/

## Tailwind

Tailwind doesn't differ much from traditional CSS. Essentially, it's a way to speed up the development process by being able to write styles quickly and cleanly directly into html (or in this case, JSX) as opposed to toggling between a stylesheet and `.html` or `.js` file.

Out of the box, Tailwind does not provide any pre-styled components like Bootstrap or MUI. It's still writing custom css. However, there are component libraries built on Tailwind that are similar (see [DaisyUI](#daisyui)).

### modern-normalize

It's worth noting that, while Tailwind does not provide pre-styled components, it is built on top of the modern-normalize library. As a result, new unstyled html components like a `<div>` or `<button>` may look slightly different than usual.

See Tailwind's page about this to see exactly what the differences are: https://tailwindcss.com/docs/preflight

modern-normalize documentation: https://github.com/sindresorhus/modern-normalize

### The @apply Rule

I use the @apply rule in `index.css` to link multiple Tailwind, and occasionally DaisyUI, classes into a single class.

```
<div id="[pageName]-content" className="flex flex-col mx-8">
```

becomes

```
<div id="[pageName]-content" className="page-content">

----

.page-content {
  @apply flex flex-col mx-8;
}
```

I do this if I ever need to reuse the exact same set of Tailwind classes in multiple different files. In cases where I didn't reuse a set of Tailwind classes, I left the classes in the JSX.

See what Tailwind says about reusing styles: https://tailwindcss.com/docs/reusing-styles

### Cheatsheet

This cheatsheet is awesome for finding the proper Tailwind class to use in place of the traditional CSS property: https://nerdcave.com/tailwind-cheat-sheet

## DaisyUI

DaisyUI is a component library, similar to something like Bootstrap, but it is built exclusively for use with Tailwind. I think I only ended up using it for the breadcrumbs sections of the pages, but they have all sorts of easy-to-implement components. I believe all of their components are fully customizable with Tailwind classes as well.

See their components: https://daisyui.com/components/

## HeadlessUI

HeadlessUI is also a component library, but a different type of one than DaisyUI. Each of the HeadlessUI components provides a specific functionality, but is completely unstyled. For example, I use HeadlessUI's Disclosure component. It allows me to completely style the Disclosure, but provides all of the functionality to open and close it so that I don't have to write any Javascript.

TLDR: DaisyUI components are pre-styled but have minimal functionality. HeadlessUI components have no styling but have built-in functionality.

HeadlessUI website: https://headlessui.com/

A better description of headless components: https://medium.com/@nirbenyair/headless-components-in-react-and-why-i-stopped-using-ui-libraries-a8208197c268

## Heroicons

A library of icons I installed so that I didn't have to paste in the SVGs for each icon. The installed library is built on Tailwind, but it's possible to use the SVGs from the website with any project.

Essentially cleans up code where icons are used. This:

```
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" strokeWidth={1.5} stroke="currentColor" className="w-6 h-6">
  <path strokeLinecap="round" strokeLinejoin="round" d="M2.25 12l8.954-8.955c.44-.439 1.152-.439 1.591 0L21.75 12M4.5 9.75v10.125c0 .621.504 1.125 1.125 1.125H9.75v-4.875c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125V21h4.125c.621 0 1.125-.504 1.125-1.125V9.75M8.25 21h8.25" />
</svg>
```

becomes this:

```
import { HomeIcon } from '@heroicons/react/24/outline'

<HomeIcon className="h-6 w-6" />
```

Heroicons documentation: https://github.com/tailwindlabs/heroicons