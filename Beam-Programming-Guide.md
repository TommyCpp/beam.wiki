> Note of https://beam.apache.org/documentation/programming-guide/

# Overview
To run Beam, create a pipeline with execution options.


- `Pipeline`: encapsulate data processing task from start to finish. 
   - Defines how to read data, transform data and write output data
   - Specify the execution options 

- `PCollection`: represents a distributed data set. 
   - The data set can be:
      - *bounded*, comes from a fixed source like a file.
      - *unbounded*, comes from a continuously updated source.

- `PTransform`: a data processing operations, it takes from a one or more `PCollection` objects as input, processing function on `PColletion`, and produces zero or more output `PCollection` objects.

---
A typical beam driver program works as follows:
- Create a Pipeline object
- Create an initial PCollection for pipeline data
  - using IOs to read data from external or using a `Create` transform to build a `PCollection` from in-memory data.
- Apply `PTransform`s to each `PCollection` **without modifying the input collection**
- Use IOs to write the final transformed `PCollection`(s) to external source.
- Run the pipeline using the designated Pipeline Runner.

# Creating a pipeline
# PCollections
