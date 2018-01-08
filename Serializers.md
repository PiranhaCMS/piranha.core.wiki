By default, all **field** values are stored as `JSON`. Although this is very flexible and compatible it's not always the best when trying the get your data searchable in good way in the database. Serializers give you the option to specify how data should saved & loaded from the database for your custom fields.

## The ISerializer interface

In order to create a serializer you must implement the `ISerializer` interface from the `Piranha.Extend` namespace.

#### Serialize

    string Serialize(object obj)

This method serializes the field value to a string that can be stored in the database.

#### Deserialize

    object Deserialize(string str)

This method deserializes the given string into the object type of the field value.

## An example serializer

As an example lets look at the serializer for the standard `ImageField`. This serializer only stores the actual Id of the referenced image in the database as its value.

    public class ImageFieldSerializer : ISerializer
    {        
        /// <summary>
        /// Serializes the given object.
        /// </summary>
        /// <param name="obj">The object</param>
        /// <returns>The serialized value</returns>
        public string Serialize(object obj) {
            if (obj is Fields.ImageField) {
                return ((Fields.ImageField)obj).Id.ToString();
            }
            throw new ArgumentException("The given object doesn't match the serialization type");
        }

        /// <summary>
        /// Deserializes the given string.
        /// </summary>
        /// <param name="str">The serialized value</param>
        /// <returns>The object</returns>
        public object Deserialize(string str) {
            return new Fields.ImageField() {
                Id = !string.IsNullOrEmpty(str) ? new Guid(str) : (Guid?)null
            };
        }
    }

## Registering a Serializer

You register your custom serializers in the application startup. The core serializers are registered when calling `Piranha.App.Init()`. This is how the ImageSerializer is registered.

    serializers.Register<Extend.Fields.ImageField>(new ImageFieldSerializer());

This basically lets Piranha know that when an `ImageField` is loaded from, or saved to the database, the specified serializer should be used.