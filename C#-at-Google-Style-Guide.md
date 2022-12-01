# Style

This style guide is for C# code developed internally at Google, and is the default style for C# code at Google. It makes stylistic choices that conform to other languages at Google, such as Google C++ style and Google Java style.

# Formmating guidelines

## Naming rules
  Naming rules follow [Microsoft’s C# naming guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines). Where Microsoft’s naming guidelines are unspecified (e.g. private and local variables), rules are taken from the [CoreFX C# coding guidelines](https://github.com/dotnet/runtime/blob/master/docs/coding-guidelines/coding-style.md)

Rule summary:

 Code
> >    * Names of classes, methods, enumerations, public fields, public properties, namespaces: **PascalCase**
> >    * Names of local variables, parameters: **camelCase**.
> >    * Names of private, protected, internal and protected internal fields and properties: **_camelCase**.
> >    * Naming convention is unaffected by modifiers such as const, static, readonly, etc.
> >    * For casing, a “word” is anything written without internal spaces, including acronyms. For example, MyRpc instead of MyRPC.
> >    * Names of interfaces start with I, e.g. IInterface.

Files

> > * Filenames and directory names are PascalCase, e.g. MyFile.cs.
> > * Where possible the file name should be the same as the name of the main class in the file, e.g. MyClass.cs.
> > * In general, prefer one core class per file.

Organization

> > * Modifiers occur in the following order: public protected internal private new abstract virtual override sealed static readonly extern unsafe volatile async.
> > * Namespace using declarations go at the top, before any namespaces. using import order is alphabetical, apart from System imports which always go first.

> > * Class member ordering:

> > > * Nested classes, enums, delegates and events.
> > > * Static, const and readonly fields.
> > > *  Fields and properties.
> > > * Constructors and finalizers.
> > > *  Methods.

> > * Within each group, elements should be in the following order:

> > > * Public.
> > > * Internal.
> > > * Protected internal.
> > > * Protected.
> > > * Private.

# C# coding guidelines

## Constants

* Variables and fields that can be made const should always be made const.
* If const isn’t possible, readonly can be a suitable alternative.
* Prefer named constants to magic numbers.

## IEnumerable vs IList vs IReadOnlyList

* For inputs use the most restrictive collection type possible, for example IReadOnlyCollection / IReadOnlyList / IEnumerable as inputs to methods when the inputs should be immutable.
* For outputs, if passing ownership of the returned container to the owner, prefer IList over IEnumerable. If not transferring ownership, prefer the most restrictive option.

## Generators vs containers

* Use your best judgement, bearing in mind:

    * Generator code is often less readable than filling in a container.
    * Generator code can be more performant if the results are going to be processed lazily, e.g. when not all the results are needed.
    * Generator code that is directly turned into a container via ToList() will be less performant than filling in a container directly.
    * Generator code that is called multiple times will be considerably slower than iterating over a container multiple times.


## Property styles

* For single line read-only properties, prefer expression body properties (=>) when possible.
* For everything else, use the older { get; set; } syntax.

## Expression body syntax

For example:
```csharp
 int SomeProperty => _someProperty
```
* Judiciously use expression body syntax in lambdas and properties.
* Don’t use on method definitions. This will be reviewed when C# 7 is live, which uses this syntax heavily.
* As with methods and other scoped blocks of code, align the closing with the first character of the line that includes the opening brace. See sample code for examples.

## Structs and classes:

* Structs are very different from classes:

    * Structs are always passed and returned by value.
    * Assigning a value to a member of a returned struct doesn’t modify the original - e.g. transform.position.x = 10 doesn’t set the transform’s position.x to 10; position here is a property that returns a Vector3 by value, so this just sets the x parameter of a copy of the original.
    *  Almost always use a class.
    * Consider struct when the type can be treated like other value types - for example, if instances of the type are small and commonly short-lived or are commonly embedded in other objects. Good examples include Vector3, Quaternion and Bounds.
    * Note that this guidance may vary from team to team where, for example, performance issues might force the use of structs.

## Lambdas vs named methods

* If a lambda is non-trivial (e.g. more than a couple of statements, excluding declarations), or is reused in multiple places, it should probably be a named method.

## Field initializers

* Field initializers are generally encouraged.

## Extension methods

* Only use an extension method when the source of the original class is not available, or else when changing the source is not feasible.
* Only use an extension method if the functionality being added is a ‘core’ general feature that would be appropriate to add to the source of the original class.
      * Note - if we have the source to the class being extended, and the maintainer of the original class does not want to add the function, prefer not using an extension method.
* Only put extension methods into core libraries that are available everywhere - extensions that are only available in some code will become a readability issue.
* Be aware that using extension methods always obfuscates the code, so err on the side of not adding them.



