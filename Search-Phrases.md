Since version 0.5.8 MuWire supports phrases in search terms.  If you surround several words in quotation marks, you will only see results that match all those words in that order, either in the file name or in the comment.

You can also mix phrases with regular keywords, as demonstrated in the example below

### Examples

Let's say you have three shared files:

1. "My Siamese cat videos.avi"
2. "Videos of my Siamese cat.avi"
3. "Cat videos of my Siamese.avi"

Then the following searches will return the following results:

* `cat videos` - 1,2,3
* `"cat videos"` - 1,3  
* `"siamese cat videos"` - 1
* `siamese "cat videos"` - 1,3
