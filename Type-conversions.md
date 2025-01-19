In an effort to minimize boilerplate, Rapier provides automatic type conversion as part of its core feature set. This allows users to provision configuration data in whatever data type they require, as opposed to having to write a conversion factory method every time.

# Example

The following Dagger component uses type conversion to provision an environment variable as a `long`:

    @Component(modules = RapierExampleComponentEnvironmentVariableModule.class)
    public interface ExampleComponent {
        /**
         * Get timeout in milliseconds from environment variable TIMEOUT, or use the
         * default of 30000 if not present
         */
        @EnvironmentVariable(value="TIMEOUT", defaultValue="30000")
        public long timeout();
    }

Environment variables are provided as a `String` by default. This method requests the environment variable `TIMEOUT` as a `long`, which causes Rapier to generate a `@Provides` method for the `TIMEOUT` environment variable as a `long`.

# Standard conversions

## From `java.lang.String`

Most Rapier modules provide their configuration data as a `String` by default. These modules generally support the following type conversions:

* Primitives (i.e., `byte`, `short`, `int`, `long`, `char`, `float`, `double`, `boolean`)
* Boxed primitives (i.e., `Byte`, `Short`, `Integer`, `Long`, `Character`, `Float`, `Double`, `Boolean`)
* Types `T` with a method `public static T fromString(String)`
* Types `T` with a method `public static T valueOf(String)`
* types `T` with a constructor `public T(String)`

## From `java.util.List<java.lang.String>`

Some Rapier modules also provide their configuration data as a `List<String>`. These modules generally support the following type conversions:

* List types `java.util.List<T>` for any reference scalar type `T` with a conversion from `String`
* Types `T` with a method `public static T valueOf(List<String>)`
* Types `T` with a constructor `public T(List<String>)`

# Exceptions

If the converted parameter is not nullable and the conversion results in a `null` value, then an `IllegalStateException` is thrown.

If the conversion results in an exception of any type, then a `IllegalArgumentException` is thrown with the original exception as the cause.

