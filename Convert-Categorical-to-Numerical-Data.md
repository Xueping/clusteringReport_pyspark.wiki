#Index and Encode
```python
def indexAndEncode(processedData,features):
    
    encodedFinal = processedData
    for feature in features:
        
        stringIndexer = StringIndexer(inputCol=feature, outputCol=feature+"Index")
        model = stringIndexer.fit(encodedFinal) # Input data-frame is the cleaned one from above
        indexed = model.transform(encodedFinal)
        encoder = OneHotEncoder(dropLast=False, inputCol=feature+"Index", outputCol=feature+"Vec")
        encodedFinal = encoder.transform(indexed)

    return encodedFinal
```

#Parse OneHot Vector to Features

Accessing Data in Spark DataFrame likes accessing value in Dict by key. E.g.: line[of] in following code.

```python
def parseRowOneHotRegression(line, categoricalFeatures,originalFeature):
     
    feature = []
       
    for of in originalFeature:
        feature.append(line[of])
        
    for f in categoricalFeatures:
        feature.extend(line[f+'Vec'].toArray())
         
    return  (Vectors.dense(feature),line)
```

