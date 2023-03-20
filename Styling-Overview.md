# Styling Overhaul Overview

An overview of changes made to the Datastore Web App surrounding the styling overhaul.

## Page Structure

I tried to make each page follow the same structure and re-use classes and components where possible. The general page structure looks like this (extra whitespace added for readability):

```
<div id="[pagename]-wrapper" className="page-wrapper>

  <div id="[pagename]-breadcrumbs" className="custom-breadcrumbs">
    ...breadcrumb content
  </div>

  <div id="[pagename]-content" className="page-content">

    <PageTitle pageName="[pagename]"/>  See 'New Components' section

    ...page-specific content

  </div>
</div>
```

Each of the classes passed in the "className" attribute of each div is defined in `index.css`. The [pagename] parts in the above example are replaced with the page's actual name in practice.

## Page-Specific Content

## New Components

### PageTitle

## Tailwind

## HeadlessUI

## DaisyUI

## AG-Grid