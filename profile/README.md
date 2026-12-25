# Welcome to go-api-libs!

This organization is dedicated to creating and maintaining high-quality API libraries for Go. Our mission is to simplify API integration for developers by providing tools that are both efficient and accurate.

Here are typed Go clients for APIs such as [Notion](https://github.com/go-api-libs/notion), [TMDB](https://github.com/go-api-libs/themoviedb) and [Toggl](https://github.com/go-api-libs/toggl). See [every library](https://github.com/orgs/go-api-libs/repositories) in the repository list.

## Why use them

- **Typed from real answers.** Each library is generated from an OpenAPI specification enhanced with real requests and responses, so its types are what the API actually sends, not only what its documentation says. The recorded calls are replayed in the library's own tests.
- **A fake for your tests.** A library comes with a fake of its API, so your tests run against the real client without touching the network.
- **Not only for Go.** Each library ships its OpenAPI specification on its own, in `api/openapi.json`, for any language's generator.
- **Errors handled alike.** Every library reports failures through [api](https://github.com/go-api-libs/api), so one way of handling errors works for every API.

## Start in a minute

Every library is used the same way. Here `NAME` stands for the library, such as `notion` or `toggl`, and `GetThing` for one of its calls:

```shell
go get github.com/go-api-libs/NAME/pkg/NAME
```

```go
c, err := NAME.NewClient() // reads its credentials from the environment
if err != nil {
	panic(err)
}

thing, err := c.GetThing(ctx, id)
if err != nil {
	panic(err)
}
```

In your tests, the same client calls a fake that answers only what you give it:

```go
type fake struct{ NAME.UnimplementedService }

func (fake) GetThing(context.Context, NAME.ThingID) (*NAME.Thing, error) {
	return &NAME.Thing{Name: "example"}, nil
}

func TestFavourite(t *testing.T) {
	c := NAMEtest.NewClient(t, fake{})
	// ...
}
```

Every call a library makes is a method of its client, and `NewClient`'s documentation names any variables it reads its credentials from.

## How they are made

Real calls to the API are recorded with [cassette](https://github.com/MarkRosemaker/cassette). [openapi-enrich](https://github.com/MarkRosemaker/openapi-enrich) builds the OpenAPI specification up from them, [openapi-flatten](https://github.com/MarkRosemaker/openapi-flatten) and [openapi-compress](https://github.com/MarkRosemaker/openapi-compress) give every type a name and merge the duplicates, and [openapi-codegen](https://github.com/MarkRosemaker/openapi-codegen) generates the client, the fake and the tests. All of these tools are open source too.

<table><tr>
<td align="center" width="25%"><a href="https://github.com/MarkRosemaker/openapi-enrich"><img src="https://raw.githubusercontent.com/MarkRosemaker/openapi-enrich/main/openapi-enrich.jpg" width="160" alt="A gopher watching envelopes fly past through binoculars while sketching in a notebook"></a><br><b>1. Infer</b><br><a href="https://github.com/MarkRosemaker/openapi-enrich">openapi-enrich</a></td>
<td align="center" width="25%"><a href="https://github.com/MarkRosemaker/openapi-flatten"><img src="https://raw.githubusercontent.com/MarkRosemaker/openapi-flatten/main/openapi-flatten.jpg" width="160" alt="A gopher flattening a stack of nested spec pages with a rolling pin, beside a tidy row of separate named cards"></a><br><b>2. Name</b><br><a href="https://github.com/MarkRosemaker/openapi-flatten">openapi-flatten</a></td>
<td align="center" width="25%"><a href="https://github.com/MarkRosemaker/openapi-compress"><img src="https://raw.githubusercontent.com/MarkRosemaker/openapi-compress/main/openapi-compress.jpg" width="160" alt="A gopher pressing a tall stack of identical boxes down into a single box"></a><br><b>3. Deduplicate</b><br><a href="https://github.com/MarkRosemaker/openapi-compress">openapi-compress</a></td>
<td align="center" width="25%"><a href="https://github.com/MarkRosemaker/openapi-codegen"><img src="https://raw.githubusercontent.com/MarkRosemaker/openapi-codegen/main/openapi-codegen.jpg" width="160" alt="A gopher cranking a machine that turns a rolled-up scroll into a stack of printed pages"></a><br><b>4. Generate</b><br><a href="https://github.com/MarkRosemaker/openapi-codegen">openapi-codegen</a></td>
</tr></table>

## Common types

The [types](https://github.com/go-api-libs/types) repository defines common data types like email addresses, with built-in marshalling, unmarshalling, and validation capabilities, so the libraries agree on them.

**Made with love by [MarkRosemaker](https://github.com/MarkRosemaker)** - Join me in making API interactions in Go more intuitive and efficient!
