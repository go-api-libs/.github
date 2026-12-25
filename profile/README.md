# Welcome to go-api-libs!

This organization is dedicated to creating and maintaining high-quality API libraries for Go. Our mission is to simplify API integration for developers by providing tools that are both efficient and accurate.

Here are typed Go clients for APIs such as [Notion](https://github.com/go-api-libs/notion), [TMDB](https://github.com/go-api-libs/themoviedb) and [Toggl](https://github.com/go-api-libs/toggl). See [every library](https://github.com/orgs/go-api-libs/repositories) in the repository list.

## Why use them

- **Typed from real answers.** Each library is generated from an OpenAPI specification enhanced with real requests and responses, so its types are what the API actually sends, not only what its documentation says. The recorded calls are replayed in the library's own tests.
- **A fake for your tests.** A library comes with a fake of its API, so your tests run against the real client without touching the network.
- **Not only for Go.** Each library ships its OpenAPI specification on its own, in `api/openapi.json`, for any language's generator.
- **Errors handled alike.** Every library reports failures through [api](https://github.com/go-api-libs/api), so one way of handling errors works for every API.

## Start in a minute

```shell
go get github.com/go-api-libs/themoviedb/pkg/themoviedb
```

```go
c, err := themoviedb.NewClient() // reads TMDB_API_TOKEN
if err != nil {
	panic(err)
}

movie, err := c.GetMovie(ctx, 550, nil)
if err != nil {
	panic(err)
}

fmt.Println(movie.Title)
```

In your tests, the same client calls a fake that answers only what you give it:

```go
type fake struct{ themoviedb.UnimplementedService }

func (fake) GetMovie(context.Context, themoviedb.MovieID, *themoviedb.GetMovieParams) (*themoviedb.MovieDetails, error) {
	return &themoviedb.MovieDetails{MovieCommon: themoviedb.MovieCommon{Title: "Fight Club"}}, nil
}

func TestFavourite(t *testing.T) {
	c := themoviedbtest.NewClient(t, fake{})
	// ...
}
```

Every call a library makes is a method of its client, and `NewClient`'s documentation names any variables it reads its credentials from.

## How they are made

Real calls to the API are recorded with [cassette](https://github.com/MarkRosemaker/cassette). [openapi-enrich](https://github.com/MarkRosemaker/openapi-enrich) builds the OpenAPI specification up from them, [openapi-flatten](https://github.com/MarkRosemaker/openapi-flatten) and [openapi-compress](https://github.com/MarkRosemaker/openapi-compress) give every type a name and merge the duplicates, and [openapi-codegen](https://github.com/MarkRosemaker/openapi-codegen) generates the client, the fake and the tests. All of these tools are open source too.

## Common types

The [types](https://github.com/go-api-libs/types) repository defines common data types like email addresses, with built-in marshalling, unmarshalling, and validation capabilities, so the libraries agree on them.

**Made with love by [MarkRosemaker](https://github.com/MarkRosemaker)** - Join me in making API interactions in Go more intuitive and efficient!
