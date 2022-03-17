# MAIN

## Types

### type [FlagOptions](/main.go#L28)

`type FlagOptions struct { ... }`

FlagOptions struct

### type [Products](/main.go#L44)

`type Products []string`

Products is a list of UUIDs as strings

#### func (*Products) [Set](/main.go#L190)

`func (p *Products) Set(v string) error`

#### func (*Products) [String](/main.go#L187)

`func (p *Products) String() string`

## Sub Packages

* [cavi](./cavi)


# CAVI Go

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

### func [AllowableHost](/util.go#L21)

`func AllowableHost(s string) error`

AllowableHost checks the user input to see if is in the list and active

### func [CheckService](/download.go#L78)

`func CheckService(u string) (*http.Response, error)`

CheckService sends a simple GET request to see if the service is up

### func [Extract](/extract.go#L26)

`func Extract(url url.URL)`

Extract reads the extract payload and writes to standard out

### func [GetResponse](/download.go#L87)

`func GetResponse(u string) (*http.Response, error)`

GetResponse

### func [GetResponseBody](/download.go#L103)

`func GetResponseBody(u string) ([]byte, error)`

GetResponseBody reads the body of the response from a GET request

### func [GitClone](/gogit.go#L12)

`func GitClone(d string, o *git.CloneOptions) error`

GitClone is a simple go-git clone implementation

### func [GitPull](/gogit.go#L28)

`func GitPull(r *git.Repository, po *git.PullOptions) error`

GitPull is a simple go-git pull implementation

### func [GitRepo](/gogit.go#L52)

`func GitRepo(u string, remote string, ref plumbing.ReferenceName, d string) error`

GitRepo is a simple go-git implementation to clone if not exists

### func [Grid](/grid.go#L12)

`func Grid(url url.URL, p Payload, t int, tk string) (string, error)`

Grid POST request to Cumulus download

## Types

### type [Filename](/download.go#L15)

`type Filename string`

Filename is a string representing the DSS file

#### func (*Filename) [DownloadDss](/download.go#L135)

`func (fn *Filename) DownloadDss(url string, d string) error`

DownloadDSS takes the Cumulus returned download url,
creates a temporary dirctory on the user's machine, and
copies the file to that directory

### type [Payload](/download.go#L18)

`type Payload struct { ... }`

Payload struct for posting to the Cumulus API

### type [Site](/extract.go#L16)

`type Site struct { ... }`

Site struct represents the payload from the extract GET request

### type [UpdateStatus](/download.go#L26)

`type UpdateStatus struct { ... }`

UpdateStatus struct to get status from POST

#### func (*UpdateStatus) [GetStatus](/download.go#L34)

`func (us *UpdateStatus) GetStatus(u string)`

GetStatus unmarshal response to UpdateStatus

#### func (*UpdateStatus) [PostPayload](/download.go#L46)

`func (us *UpdateStatus) PostPayload(u string, p Payload, t string) error`

PostPayload POST request to URL using a bearer token

---
Readme created from Go doc with [goreadme](https://github.com/posener/goreadme)
