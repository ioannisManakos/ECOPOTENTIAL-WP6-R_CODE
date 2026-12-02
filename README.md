# ECOPOTENTIAL WP6: an NDVI threshold example in R

This example uses a Landsat image of Gewata to show how a threshold changes which pixels remain visible. The [R script](src/main/app-resources/node/run.R) calculates the Normalized Difference Vegetation Index (NDVI) from the near-infrared and red bands, then applies an example threshold of 0.4. This value illustrates the method; it is not a general rule for identifying vegetation.

The script writes two different files in its working directory:

| File | What it contains |
| --- | --- |
| `mymatrix.txt` | A mask: valid pixels below 0.4 are marked 0; those at or above 0.4 are marked 1. |
| `ndvi10.tif` | A three-band image with below-threshold pixels set to zero. Despite its name, it is not a raster of NDVI values. |

The example image is not bundled: the script attempts to download `gewata.zip` from an external address. It uses older R packages, including `rgdal`. If revisiting the example, use a fresh R session and a separate working folder: the script clears the session workspace and can overwrite previous outputs.
