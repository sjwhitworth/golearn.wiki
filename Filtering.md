Golearn supports discretisation of `FloatAttributes` to `CategoricalAttributes` through fixed-width histogram binning and variable-width Chi-Merge binning. 

## Histogram binning
**Code excerpt: Histogram binning**
````go
inst, _ := base.ParseCSVToInstances("../examples/datasets/iris_headers.csv", true)
binAttr := inst.AllAttributes()[0]
filt := NewBinningFilter(inst, 10)
filt.AddAttribute(binAttr)
filt.Train()
instf := base.NewLazilyFilteredInstances(inst, filt)
````
* `NewBinningFilter` creates the filter, using the structure and data from the given training Instances. The second parameter controls the number of bins used for each Attribute.
* Each FloatAttribute must be added using `AddAttribute`. All of the FloatAttributes can be added at once using the `AddAllNumericAttributes` function.
* `Build` searches for the maximum and minimum values of each FloatAttribute and determines the bin-width.
* `Run` discretises the Instances in place (IMPORTANT: this means that some data may be lost). 

## Chi-Merge binning
Chi-Merge binning is a supervised technique which iteratively merges initial bins so long as the merge doesn't affect the class distribution in the combined bin in a manner that's statistically significant. [Bramer](http://books.google.co.uk/books?id=Bbw_AAAAQBAJ&pg=PA115&dq=ChiMerge&hl=en&sa=X&ei=J5zTU-CjDa6p7Abe6YHoCQ&ved=0CCEQ6AEwAA#v=onepage&q=ChiMerge&f=false) gives a comprehensive overview of the algorithm. 

**Code excerpt: Chi-Merge binning**
````go
inst, _ := base.ParseCSVToInstances("../examples/datasets/iris_headers.csv", true)
attrs := make([]int, 1)
attrs[0] = 0
inst.Sort(base.Ascending, attrs)
filt := NewChiMergeFilter(inst, 0.90)
filt.AddAttribute(inst.GetAttr(0))
filt.Train()
instf := base.NewLazilyFilteredInstances(inst, filt)
````
* Instances must be sorted by the Attribute used for ChiMerge before Build() is called. This effectively limits ChiMerge to operating on one Attribute at a time. This is a bug. Use multiple ChiMerge filters if further discretisation is needed. 
* `NewChiMergeFilter` is used to generate the filter. The second argument is the significance level (in this case 90%). Chi-Merge won't merge adjacent bins if the Chi-Merge statistic is outside of the confidence level indicated by this significance threshold.
* `Build` computes the Chi-Merge bins
* `Run` discretises a set of Instances in place. If a value is lower than or higher than the lowest or highest training value seen, it's assigned the lowest or highest bin.

## Support status
<table>
<tr>
<td>Operating Systems</td><td>Mac OS X 10.8 <br /> Ubuntu 14.04</td></tr>
<tr><td>Go version</td><td>1.2</td></tr>
<tr><td>GoLearn version</td><td>0.1</td></tr>
<tr><td>Support status</td><td>Current</td>
<tr><td>Next revision</td><td>On version upgrade</td></tr>
</table>