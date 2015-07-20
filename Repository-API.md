In this page is described the API used by the OMEN application to communicate with an Omen Repository (or compatible repositories).

Default base path set into the OMEN application is: **/api/v1**

# Dependencies

## Checking
   * URL: /api/v1/dependency/check
   * Type: POST
   * Request:
`
{
    "deps": [
        {
            "package": "sampleDeps",
            "version": {"operator":"=", "major":"0", "minor":"1", "patch":"2"}
        },
        {
            "package": "sampleNoDeps",
            "version": {"operator":"=", "major":"0", "minor":"1", "patch":"*", "like":true}
        }
    ]
}
`