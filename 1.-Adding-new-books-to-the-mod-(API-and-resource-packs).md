# Adding new books

Guidebook has 3 ways to declare new books, designed for different purposes:

1. [Using the book registry API](#book-registry).
2. [Using the configuration folder](#configuration-folder).
3. [Using resource packs](#resource-packs).

## Book Registry

When using Guidebook for your mod, the preferred way to access the registry is through the BookRegistryEvent. 

```java
@Optional.Method(modid="gbook")
@SubscribeEvent
public static void registerBook(BookRegistryEvent event) {
    event.register(new ResourceLocation("modid:xml/book.xml"));
}
```

The `@Optional` annotation is needed to prevent a hard-dependency on the mod. The event parameter has a register method, that can be used to perform the registration.

In order for this event to run, you need to annotate the class with `@Mod.EventBusSubscriber`.

## Configuration Folder

If you are a modpack author, you may want to add custom books available to everyone using your pack. This can be done by using the `config/books/` folder. This folder will behave like a resource pack, except the contents inside will be limited to the `gbook` resource domain. that is, `config/books/` behaves as the `assets/gbook/` part of the folder structure of a resource pack.

See the following section for details on how to declare books in a resource pack.

## Resource Packs

The final way to provide books is to use a resource pack. This is useful for adventure map developers, and users who just want some extra books without unnecessary hassle.

The most important resource will be the `books.json` file, which will have to reside at the root of any resource domain. That is, in a folder like `assets/[ANY NAME HERE]/books.json`. Keep in mid that the resource domain must be lowercase, like `minecraft`.

This JSON-formatted file will contain a single array, with the list of books inside.

```json
[ "domain1:path/book1.xml", "domain2:path/book2.xml" ]
```

The `books.json` files are additive. That means an upper resource pack will not be able to remove books registered by a lower one, unlike normal resources which are replaced by upper packs.

## Remarks

If you don't know what resource domain to use, the preferred fallback should always be `gbook` and not `minecraft`. This is to avoid any potential future conflicts if Mojang ever decides to add resource-based custom books to the game. 

An example of structure is as follows:

```
assets/
  gbook/
    books.json -- with contents [ "gbook:books/book1.xml", "gbook:books/book2.xml" ]
    books/
      book1.xml
      book2.xml
```

If you use the configuration folder instead (for a modpack), this will be:

```
config/books/
    books.json -- with contents [ "gbook:books/book1.xml", "gbook:books/book2.xml" ]
    books/
      book1.xml
      book2.xml
```
