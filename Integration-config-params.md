# Minimal working example

```yaml
input_file: '/data/test.fits'
output_file: '/data/test_out.fits'
model_time: !q [1000, Myr]
timestep: 8
eps: !q [0.2, kpc]
```

This configuration file will integrate model from `test.fits` for 1000 million years with timestep of 1000*2^(-8) Myr and softening distance of 0.2 kpc.