## Minimal working example

```yaml
output_file: '/data/test.fits'

objects: 
  - type: 'body'
    mass: !q [4.e+8, MSun]
    position: !q [[0, 0, 0], kpc]
    velocity: !q [[0, 0, 0], kms]
```

## Reference

### File
| Name of parameter | Type     | Reqired? | Default value | Description                                            |
|-------------------|----------|----------|---------------|--------------------------------------------------------|
| output_file       | string   | yes      | -             | Full path to file where the snapshot would be exported |
| overwrite         | bool     | no       | False         | If True will overwrite if file already exists          |
| objects           | []Object | yes      | -             | Represents list of objects to add to the snapshot      |

### Object
| Name of parameter | Type     | Reqired? | Default value | Description                                            |
|-------------------|----------|----------|---------------|--------------------------------------------------------|
| output_file       | string   | yes      | -             | Full path to file where the snapshot would be exported |
| overwrite         | bool     | no       | False         | If True will overwrite if file already exists          |
| objects           | []Object | yes      | -             | Represents list of objects to add to the snapshot      |