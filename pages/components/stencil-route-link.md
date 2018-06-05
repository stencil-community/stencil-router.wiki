This component is used to render links to defined routes.  It applys a specific style based on whether the link matches the current location.

| property            | type          | description                     |
|:------------------- |:-------------:| ------------------------------- |
| **url**             | *string*      | the pathname to link to.
| **exact**           | *boolean*     | If true then only apply the active class when the url matches exactly to the location.
| **activeClass**     | *string*      | The class to apply if the link matches the current location. This defaults to 'link-active'.