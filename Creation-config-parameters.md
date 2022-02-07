## Minimal working example

```yaml
output_file: '/data/test.fits'

objects: 
  - type: 'body'
    mass: !q [4.e+8, MSun]
    position: !q [[0, 0, 0], kpc]
    velocity: !q [[0, 0, 0], kms]
```