Serializers control how **Field values** are stored in the database. By default, fields are serialized as `JSON` when stored in the database, and even though this is very flexible it's usually not very good when performing **queries** on the data.

All of the core Fields in Piranha have serializers registered that make that stored data as readable and easy to query as possible. For example, the `DocumentField`, `ImageField`, `MediaField` and `VideoField` only store the Id of the referenced media asset as a string in the database.

For more information of how to create serializers for your own Fields, please refer to [[Custom Serializers]].