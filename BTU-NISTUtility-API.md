The NISTUtility Module API:


convertNIST(in_source, image_format, out_source, convert_options={})

in_source - string literal: input source file/directory 

out_source - string literal: output source file/directory 

image_format - string literal: image format to be stored in new NIST file(s)

convert_options - map: options such as which finger indexes to include/exclude in new NIST file(s)


Example code:

1) Include finger indexes of 1-4 only in a new NIST file with "jpeg" images stored. 

   import NISTutility as nu
   convert_options={ 'include_finger_index':{1,2,3,4}   }
   nu.convertNIST("test.eft", "jpeg", "test_new.eft", convert_options)




