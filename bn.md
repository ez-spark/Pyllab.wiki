The _bn_ class is a layer that can be used inside the _model_ class and more specifically is included inside _cl_ layers to define group normalization layers and inside _fcl_ layers to define normalization layers. The _model_ class doesn't accept any _bn_ class not within _bn_ or _fcl_.
``` 
def __cinit__(self,int batch_size,
                   int vector_input_dimension, 
                   bint does_have_learning_parameters = True, 
                   bint does_have_arrays = True, 
                   bint is_only_for_feedforward = False):
```
- @_batch_size_ indicates group dimension of the inputs that must be normalized. For example, in a group normalization case it indicates the channels that must be normalized to each other.

- @_vector_dimension_ is the size of the input of each instance of the batch as well as the output
- @_does_have_learning_parameters_ initialize the class with all the arrays needed for the feed forward and back propagation as well as the learning parameters as the mean and std computed.
- @_does_have_arrays_ if set to false the class will not have any array allocated.
- @_is_only_for_feedforward_ if set to True the class will not have any array for the back propagation.

- ```def save(self,number_of_file)```
  - @_number_of_file_ will save the class in binary format in a file with name number_of_file.bin where number is an integer
- ```def get_size(self)```
  - returns the number of bytes that more or less this class would occupy
- ```def make_it_only_for_ff(self)```
  - deallocates all the arrays needed for the back propagation
- ```def reset(self)```
  - usually used after each feed forward or back propagation or both
- ```def clip(self, float threshold, float norm)```
  - clipping gradient applied to this layer (it should not be usually used for normalization layers)
  - @_threshold_ the threashold used for the clipping
  - @_norm_ the normalization parameter