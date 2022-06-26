<p align="center">
<a><img src="https://github.com/devrath/droid-compose-clean-architecture/blob/main/assets/clean_arch_layers.png"></a>
</p>


## Data Layer

<p align="left">
<a><img src="https://github.com/devrath/droid-compose-clean-architecture/blob/main/assets/data_layer.png"></a>
</p>

* It is the innermost layer
* There are mappers also that help in conversion of `DTO` and `Entities`.
* The representations are such a way that they are easy to be consumed in the presentation layer.

## Domain Layer

<p align="left">
<a><img src="https://github.com/devrath/droid-compose-clean-architecture/blob/main/assets/domain_layer.png"></a>
</p>

* It is the middle layer 
* It contains the use case classes that contain logic for individual functions.
* Models are something that hold data

## Presentation Layer

<p align="left">
<a><img src="https://github.com/devrath/droid-compose-clean-architecture/blob/main/assets/presentation_layer.png"></a>
</p>

* It is the outermost layer
* It contains the platform specific classes like `activities`,`fragments`
* It also contains `view-models`, unlike earlier where they used to contain the business logic that resulted in a god like class, now the `view-model` communicates to each individual `use-cases` and finally map the result to the UI state

