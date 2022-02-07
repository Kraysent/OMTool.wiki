# Minimal working example

```yaml
output_file: '/data/test.fits'

objects: 
  - type: 'body'
    mass: !q [4.e+8, MSun]
    position: !q [[0, 0, 0], kpc]
    velocity: !q [[0, 0, 0], kms]
```

This code will create FITS file with one material point of mass 4*10^8 masses of the Sun in the origin with no initial velocity.

# Reference

## File
| Name of parameter | Type       | Reqired? | Default value | Description                                            |
|-------------------|------------|----------|---------------|--------------------------------------------------------|
| `output_file`     | `string`   | `True`   | -             | Full path to file where the snapshot would be exported |
| `overwrite`       | `bool`     | `False`  | `False`       | If `True` will overwrite if file already exists        |
| `objects`         | `[]Object` | `True`   | -             | Represents list of objects to add to the snapshot      |

## Object
| Name of parameter | Type            | Reqired?       | Default value | Description                                                |
|-------------------|-----------------|----------------|---------------|------------------------------------------------------------|
| `type`            | `Enum`          | `True`         | -             | Determines the type of the object. Can be `body` or `csv`. |
| `mass`            | Scalar quantity | `type == body` | -             | [`body`] Material point would have this mass.              |
| `path`            | `string`        | `type == csv`  | -             | [`csv`] Path to csv file that stores all the points.       |
| `delimeter`       | `string`        | `False`        | `','`         | [`csv`] Delimeter between columns in csv.                  |
| `position`        | Vector quantity | `False`        | [0, 0, 0] kpc | Initial offset of the point(s).                            |
| `velocity`        | Vector quantity | `False`        | [0, 0, 0] kms | Initial velocity of the point(s).                          |
