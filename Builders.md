The [builder pattern][type-safe-builders] makes heavy use of [extension functions][extension-functions] and [lambdas with receiver][lambdas-with-receiver].


- `featureSource()` returns `SimpleFeatureCollection` uses `CollectionFeatureSource`
- `featureType()` returns `SimpleFeatureType` uses `SimpleFeatureTypeBuilder`
- `featureCollection()` returns `SimpleFeatureCollection` uses `DefaultFeatureCollection`
- `feature()` returns `SimpleFeature` uses `SimpleFeatureBuilder`
- `geometry()` returns `Geometry` uses `WKTReader2`

[type-safe-builders]: https://kotlinlang.org/docs/reference/type-safe-builders.html
[extension-functions]: https://kotlinlang.org/docs/reference/extensions.html#extension-functions
[lambdas-with-receiver]: https://kotlinlang.org/docs/reference/lambdas.html#function-literals-with-receiver

~~~kotlin
import com.vividsolutions.jts.geom.Geometry
import com.vividsolutions.jts.io.WKTReader
import org.geotools.data.collection.CollectionFeatureSource
import org.geotools.data.simple.SimpleFeatureCollection
import org.geotools.data.simple.SimpleFeatureSource
import org.geotools.feature.DefaultFeatureCollection
import org.geotools.feature.simple.SimpleFeatureBuilder
import org.geotools.feature.simple.SimpleFeatureTypeBuilder
import org.geotools.geometry.jts.WKTReader2
import org.opengis.feature.simple.SimpleFeature
import org.opengis.feature.simple.SimpleFeatureType

fun featureSource(collection: SimpleFeatureCollection): SimpleFeatureSource =
    CollectionFeatureSource(collection)

fun featureType(name: String,
                builder: SimpleFeatureTypeBuilder.() -> Unit): SimpleFeatureType =
    SimpleFeatureTypeBuilder().also {
        it.name = name
        it.builder()
    }.buildFeatureType()

fun featureCollection(schema: SimpleFeatureType,
                      id: String? = null,
                      builder: DefaultFeatureCollection.() -> Unit): SimpleFeatureCollection =
    DefaultFeatureCollection(id, schema).also {
        it.builder()
    }

fun feature(schema: SimpleFeatureType,
            id: String? = null,
            builder: SimpleFeatureBuilder.() -> Unit): SimpleFeature =
    SimpleFeatureBuilder(schema).also {
        it.builder()
    }.buildFeature(id)

fun geometry(text: String,
             reader: WKTReader = WKTReader2()): Geometry = reader.read(text)!!
~~~