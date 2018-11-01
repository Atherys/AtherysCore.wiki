# `TypeAdapterFactoryRegistry`

The `TypeAdapterFactoryRegistry` class, while a mouthful, is useful for when there are multiple interfaces with multiple implementations each, needing to be (de)serialized with Gson.

Instead of creating individual `TypeAdapterFactory` objects for each interface, a single `TypeAdapterFactoryRegistry` object may be used to organize and coordinate all such classes within a project.