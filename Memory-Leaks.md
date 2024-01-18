MAUI : https://github.com/dotnet/maui/wiki/Memory-Leaks

# Best practices

To help you to release resources that will keep the pages in memory, we have provided best practices for you.
## `Loaded` and `UnLoaded` events

There is no easy way for you to release resources for views and handlers compared to pages. There is a issue in .NET MAUI that hopefully will make the developer experience easier for you: 
https://github.com/dotnet/maui/issues/16332

But, a way to do this is to use the `Loaded` and `UnLoaded` events. Here is a summary of when the events are invoked:

Loaded:
Kjører når:
- Siden laster første gang (iOS og Android)
- Siden blir navigert tilbake til (iOS)
- Ved hot reload av siden (iOS og Android)
- Kjører når man navigerer til en ny side, men UnLoaded kjører etterpå. Derfor ikke et stort problem med mindre du gjøre “mye greier” i Loaded. (iOS)
Kjører ikke når:
- Appen går fra bakgrunn til forgrunn (iOS og Android)
- Når elementet blir synlig i en CollectionView (iOS og Android)

UnLoaded:
Kjører når:
- Siden blir navigert ut av (iOS og Android)
- Når man navigerer til en ny side, kjørt 2x (iOS)
- Når elementet forsvinner fra en CollectionView (iOS og Android)
Kjører ikke når:
- Appen går fra bakgrunnen til forgrunn (iOS og Android)