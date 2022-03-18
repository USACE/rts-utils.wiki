# CAVI Go Source

## Types

### type [FlagOptions](/USACE/rts-utils/tree/stable/go/src/main.go#L28)

`type FlagOptions struct { ... }`

FlagOptions struct

### type [Products](/USACE/rts-utils/tree/stable/go/src/main.go#L44)

`type Products []string`

Products is a list of UUIDs as strings

#### func (*Products) [Set](/USACE/rts-utils/tree/stable/go/src/main.go#L190)

`func (p *Products) Set(v string) error`

#### func (*Products) [String](/USACE/rts-utils/tree/stable/go/src/main.go#L187)

`func (p *Products) String() string`


# CAVI Go package cavi

## Variables

AllowableHosts limits the user to this list

```golang
var AllowableHosts = map[string]bool{
    "localhost":                       true,
    "cumulus-api.corps.cloud":         true,
    "develop-cumulus-api.corps.cloud": true,
    "water-api.corps.cloud":           true,
    "develop-water-api.corps.cloud":   true,
    "cumulus-api.rsgis.dev":           true,
    "develop-cumulus-api.rsgis.dev":   true,
    "water-api.rsgis.dev":             true,
    "develop-water-api.rsgis.dev":     true,
    "github.com":                      true,
    "raw.githubusercontent.com":       true,
}
```

## Functions

### func [AllowableHost](/USACE/rts-utils/tree/stable/go/src/cavi/util.go#L21)

`func AllowableHost(s string) error`

AllowableHost checks the user input to see if is in the list and active

### func [CheckService](/USACE/rts-utils/tree/stable/go/src/cavi/download.go#L78)

`func CheckService(u string) (*http.Response, error)`

CheckService sends a simple GET request to see if the service is up

### func [Extract](/USACE/rts-utils/tree/stable/go/src/cavi/extract.go#L26)

`func Extract(url url.URL)`

Extract reads the extract payload and writes to standard out

### func [GetResponse](/USACE/rts-utils/tree/stable/go/src/cavi/download.go#L87)

`func GetResponse(u string) (*http.Response, error)`

GetResponse

### func [GetResponseBody](/USACE/rts-utils/tree/stable/go/src/cavi/download.go#L103)

`func GetResponseBody(u string) ([]byte, error)`

GetResponseBody reads the body of the response from a GET request

### func [GitClone](/USACE/rts-utils/tree/stable/go/src/cavi/gogit.go#L12)

`func GitClone(d string, o *git.CloneOptions) error`

GitClone is a simple go-git clone implementation

### func [GitPull](/USACE/rts-utils/tree/stable/go/src/cavi/gogit.go#L28)

`func GitPull(r *git.Repository, po *git.PullOptions) error`

GitPull is a simple go-git pull implementation

### func [GitRepo](/USACE/rts-utils/tree/stable/go/src/cavi/gogit.go#L52)

`func GitRepo(u string, remote string, ref plumbing.ReferenceName, d string) error`

GitRepo is a simple go-git implementation to clone if not exists

### func [Grid](/USACE/rts-utils/tree/stable/go/src/cavi/grid.go#L12)

`func Grid(url url.URL, p Payload, t int, tk string) (string, error)`

Grid POST request to Cumulus download

## Types

### type [Filename](/USACE/rts-utils/tree/stable/go/src/cavi/download.go#L15)

`type Filename string`

Filename is a string representing the DSS file

#### func (*Filename) [DownloadDss](/USACE/rts-utils/tree/stable/go/src/cavi/download.go#L135)

`func (fn *Filename) DownloadDss(url string, d string) error`

DownloadDSS takes the Cumulus returned download url,
creates a temporary dirctory on the user's machine, and
copies the file to that directory

### type [Payload](/USACE/rts-utils/tree/stable/go/src/cavi/download.go#L18)

`type Payload struct { ... }`

Payload struct for posting to the Cumulus API

### type [Site](/USACE/rts-utils/tree/stable/go/src/cavi/extract.go#L16)

`type Site struct { ... }`

Site struct represents the payload from the extract GET request

### type [UpdateStatus](/USACE/rts-utils/tree/stable/go/src/cavi/download.go#L26)

`type UpdateStatus struct { ... }`

UpdateStatus struct to get status from POST

#### func (*UpdateStatus) [GetStatus](/USACE/rts-utils/tree/stable/go/src/cavi/download.go#L34)

`func (us *UpdateStatus) GetStatus(u string)`

GetStatus unmarshal response to UpdateStatus

#### func (*UpdateStatus) [PostPayload](/USACE/rts-utils/tree/stable/go/src/cavi/download.go#L46)

`func (us *UpdateStatus) PostPayload(u string, p Payload, t string) error`

PostPayload POST request to URL using a bearer token
