Frequently Asked Questions
==========================
- [Why not simply use Config.hasPathOrNull and Config.getIsNull?](#why-not-simply-use-confighaspathornull-and-configgetisnull)
- [How do you deal with default values set in reference.conf, environmental variables, or Java system properties?](#how-do-you-deal-with-default-values-set-in-referenceconf-environmental-variables-or-java-system-properties)
- [Why does Optional Config not implement all the getXXXX methods from the Config class? For example getDuration?](#why-does-optional-config-not-implement-all-the-getxxxx-methods-from-the-config-class-for-example-getduration)
- [Why doesn't the OptionalConfig class implement the Config interface?](#why-doesnt-the-optionalconfig-class-implement-the-config-interface)
- [What about using ConfigBeanFactory with the Optional annotation?](#what-about-using-configbeanfactory-with-the-optional-annotation)
- [What is the utility of allowing null values in list properties](#what-is-the-utility-of-allowing-null-values-in-list-properties)
- [Did you know Typesafe Config is no longer maintained?](#did-you-know-typesafe-config-is-no-longer-maintained)

### Why not simply use [Config.hasPathOrNull](https://lightbend.github.io/config/latest/api/com/typesafe/config/Config.html#hasPathOrNull-java.lang.String-) and [Config.getIsNull](https://lightbend.github.io/config/latest/api/com/typesafe/config/Config.html#getIsNull-java.lang.String-)?

If you used `hasPathOrNull` or `getIsNull` directly, you would have to write a good amount of boilerplate code for each _optional_ property. Chances are you'd end up making some utility methods along the way, which is how this library started.

Even then, you'd quickly realize the helper methods don't easily handle more complex cases.

So basically why not just do it right?

### How do you deal with default values set in `reference.conf`, environmental variables, or Java system properties?

There is nothing to deal with. Optional Config has no opinion on how the underlying [Config](https://lightbend.github.io/config/latest/api/com/typesafe/config/Config.html) resolves its properties.

### Why does Optional Config not implement all the `getXXXX` methods from the `Config` class? For example `getDuration`?

This was a design choice.

In generally it stems from my philosophy that methods such as [Config.getDuration](https://lightbend.github.io/config/latest/api/com/typesafe/config/Config.html#getDuration-java.lang.String-) should conform to JDK conventions. In which case, without passing a formatter, only ISO-8601 values (such as _PnDTnHnMn.nS_) should be parsable by default.

I am also not sure about the utility of such methods as opposed to just parsing the string value. Of course, people will always disagree about which units are used so often that they deserve their own methods.
   
### Why doesn't the `OptionalConfig` class implement the [Config](https://lightbend.github.io/config/latest/api/com/typesafe/config/Config.html) interface?

I thought about this, but it would be highly prohibitive.

First of all, it would be a lot of effort to implement correctly, while offering little practical utility. All methods that return `Config` objects, and all methods that return objects which themselves can be viewed as `Config` objects (e.g. `ConfigObject.toConfig()`), would have to be decorated to return `OptionalConfig` instead.

Second, if you go down that road, why not decorate `ConfigFactory` as `OptionalConfigFactory` and so on.

Third, as discussed in the question above, either it would require the implementation of all `getXXXX` methods supported by the `Config` class, or you'd be throwing a multitude of `UnsupportedOperationException`s.

Basically, nowhere near the right power-to-weight ratio to do this.

### What about using [ConfigBeanFactory](https://lightbend.github.io/config/latest/api/com/typesafe/config/ConfigBeanFactory.html) with the [Optional](https://lightbend.github.io/config/latest/api/com/typesafe/config/Optional.html) annotation?

So, this did give me pause when I started writing this library. In the end it was clear that using `ConfigBeanFactory` did not provide enough functionality.

As an example, `ConfigBeanFactory` (even though I believe there is an existing PR for this) still throws an exception if a property is set to a `null`. Which partly defeats the point of having optional properties. Also it's extremely cumbersome to have the Bean class return `Optional` values since `ConfigBeanFactory` only recognizes beans that abide by the JavaBeans conventions. 

### What is the utility of allowing `null` values in lists?
Good question. Outside of storing test data for unit tests there is probably little utility in allowing `null` values in properties referencing lists of values. And this is one of those questions where it's not clear if the utility of the feature outweighs a user's ability to accidentally shoot themselves in the foot.

But that's why in order to process `null` values you have to explicitly call `OptionalConfig.setStrictMode(false)`.

### Did you know Typesafe Config is no longer maintained?

Yes. Or rather, that's not exactly true. Lightbend has indicated that they consider the project feature complete, and don't plan to make further changes, save for severe bugs or required updates when new Java versions are published.

There is talk about creating a [community fork](https://github.com/lightbend/config/issues/789).

But this is still one of the best (imho), and widely used configuration libraries for the JVM.
