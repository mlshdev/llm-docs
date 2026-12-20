> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/contentunavailableview/search

# search

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** iOS 17.0+ · iPadOS 17.0+ · Mac Catalyst 17.0+ · macOS 14.0+ · tvOS 17.0+ · visionOS 1.0+ · watchOS 10.0+

Creates a `ContentUnavailableView` instance that conveys a search state.

## Declaration

```swift
static var search: ContentUnavailableView<SearchUnavailableContent.Label, SearchUnavailableContent.Description, SearchUnavailableContent.Actions> { get }
```

<a id="discussion"></a>

## Discussion

A `ContentUnavailableView` initialized with this static member is expected to be contained within a searchable view hierarchy. Such a configuration enables the search query to be parsed into the view’s description.

For example, consider the usage of this static member in *ContactsListView*:

```swift
struct ContactsListView: View {
    @State private var searchText = ""
    @State private var searchResults: [Contact] = []

    var body: some View {
        NavigationStack {
            List {
                ForEach(searchResults) { contact in
                    NavigationLink(contact.name, value: contact)
                }
            }
            .navigationDestination(for: Contact.self) { contact in
                ContactsView(contact)
            }
            .navigationTitle("Contacts")
            .searchable(text: $searchText)
            .overlay {
                if searchResults.isEmpty && !searchText.isEmpty {
                    ContentUnavailableView.search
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

- [search(text:)](search%28text_%29.md): Conforms when `Label` is `SearchUnavailableContent.Label`, `Description` is `SearchUnavailableContent.Description`, and `Actions` is `SearchUnavailableContent.Actions`. Creates a `ContentUnavailableView` instance that conveys a search state.
