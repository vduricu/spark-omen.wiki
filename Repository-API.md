In this page is described the API used by the OMEN application to communicate with an Omen Repository (or compatible repositories).

Default base path set into the OMEN application is: **/api/v1**

# Dependencies

## Checking
   * URL: /api/v1/dependency/check
   * Type: POST
   * Request:
```javascript
{
    "deps": [
        {
            "package": "sampleDeps",
            "version": {"operator": "=", "major": "0", "minor": "1", "patch": "*", "like": true}
        }
    ]
}
```
   * Response:
```javascript
{
  "status": "ok",
  "dependencies": {
    "sampleDeps": "http:\\/\\/omen.webdev.dev\\/api\\/v1\\/dependency\\/download\\/21b8a5c08922304aa43ec7a8bdb8912673f5c602",
    "sampleNoDeps": "http:\\/\\/omen.webdev.dev\\/api\\/v1\\/dependency\\/download\\/c1f389181fe924917f13aa0db192a83ef01d4462"
  },
  "packages": {
    "21b8a5c08922304aa43ec7a8bdb8912673f5c602": {
      "package": "sampleDeps",
      "version": "0.1.2"
    },
    "c1f389181fe924917f13aa0db192a83ef01d4462": {
      "package": "sampleNoDeps",
      "version": "0.1.1"
    }
  },
  "errors": []
}
```

**Request elements:**
   * deps: holds a list with dependencies to be installed (created from the dependencies element of the project.json file)
      * package: holds the name of the package to be installed
      * version: holds the information regarding the requested version
         * operator: how should the version string be evaluated (=, >, <, >=, <=) - see [components.md](https://github.com/thg2oo6/spark-omen/blob/master/docs/components.md)
         * major: the major version number
         * minor: the minor version number
         * patch: the patch version number
         * *like*: optional boolean element that appears only when one of the version number is marked with a star

**Response elements:**
   * status: holds the status of the request (ok - for success, error - when an error occured)
   * dependencies: holds a list with packages and their url from where to download them
      * A line from the dependencies list looks like this: `<package-name>: "http://repository/api/v1/dependency/download/<download-hash>"`
   * packages: holds a list with packages hash (the same ones that appear in the download link above) and a description about them
      * package: holds the name of the package to be installed
      * version: holds the version of the package to be installed
      * a line in the packages list looks like this: 
```javascript
"21b8a5c08922304aa43ec7a8bdb8912673f5c602": {
    "package": "sampleDeps",
    "version": "0.1.2"
}
```
   * errors: holds a list with errors
      * Inside the errors list, you will get the name of the package and the error message triggered for that package.
      * A line from the errors list looks like this:
```javascript
"errors": {
   "sampleNoDeps": {
      "message": "Multiple version for the selected package exists!"
   }
}
```
