> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/contentunavailableview/search(text:)

# search(text:)

**Framework:** SwiftUI  
**Kind:** Type Method  
**Availability:** iOS 17.0+ · iPadOS 17.0+ · Mac Catalyst 17.0+ · macOS 14.0+ · tvOS 17.0+ · visionOS 1.0+ · watchOS 10.0+

Creates a `ContentUnavailableView` instance that conveys a search state.

## Declaration

```swift
static func search(text: String) -> ContentUnavailableView<Label, Description, Actions>
```

## Parameters

- `text`: The search text query.

<a id="discussion"></a>

## Discussion

For example, consider the usage of this static member in *ContactsListView*:

```swift
struct ContactsListView: View {
    @State private var searchText = ""
    @State private var searchResults: [Contact] = []

    var body: some View {
        NavigationStack {
            CustomSearchBar(query: $searchText)
            List {
                ForEach(searchResults) { contact in
                    NavigationLink(contact.name, value: contact)
                }
            }
            .navigationDestination(for: Contact.self) { contact in
                ContactsView(contact)
            }
            .navigationTitle("Contacts")
            .overlay {
                if searchResults.isEmpty && !searchText.isEmpty {
                    ContentUnavailableView
                        .search(text: searchText)
                }
            }
            .task(id: searchText) {
                searchResults = await Contact.fetch(searchText)
            }
        }
    }
}
```

## See Also

### Getting built-in unavailable views

- [search](search.md): Conforms when `Label` is `SearchUnavailableContent.Label`, `Description` is `SearchUnavailableContent.Description`, and `Actions` is `SearchUnavailableContent.Actions`. Creates a `ContentUnavailableView` instance that conveys a search state.
