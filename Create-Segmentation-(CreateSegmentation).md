The algorithm space for image segmentation is vast, and so is the size of the datasets.  Because of this, the create segmentation workflow implements a very light-weight solution that simply divides the volume into overlapping regions, performs segmentation on each one, and stitches the results.

## Defining a Custom Segmentation Plugin

The current architecture allows users to define their own plugins which inherit from the `Segmentor` class in `DVIDSparkServices.reconutils.Segmentor`.  A simple (untested) placeholder example is located in `DVIDSparkServices/reconutils/plugins`.  Also, `Segmentor` implements a naive watershed strategy if nothing is defined (tested).

Simply define a class with the same name as the file and add to the plugin directory.  That plugin can be specified, along with any custom options, in the json config file for `CreateSegmentation`.  The main function that needs to be implemented is `segment()`:

```python
def segment(self, gray_chunks):
    """
    Simple, default seeded watershed off of grayscale
    Overwrite with custom implementation.

    Args:
        gray_chunks (RDD) = (subvolume key, (subvolume, numpy grayscale))
    Returns:
        segmentation (RDD) as (subvolume key, (subvolume, numpy compressed array))

    """
```

## Architectural Decisions

It is important to provide reasonable context for a segmentation algorithm to perform well.  The package currently defaults to 512x512x512 regions as a size that will fit in a single-machine's memory and also provide reasonable context.  It is also important to provide some overlap to enable stitching between the subvolumes.

The current workflow is rather restricted to this batch and stitch technique.  However, implementing this simple infrastructure in Spark allows for potential future enhancements in solving large global constraints or performing operations that require fast, distributed in-memory operations.  The goal of this workflow long-term is to become more modular/componentized and to allow for more sophisticated workflows going forward.  It is also should make large-volume segmentation and exploration accessible to a larger audience.
