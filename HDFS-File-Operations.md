#Read json file from HDFS
```python
    cat = **subprocess**.Popen(["hadoop", "fs", "-cat", confFile], stdout=subprocess.PIPE)
     
    #concenate string to JSON 
    jsonStr = ''
    for line in cat.stdout:
        jsonStr = jsonStr + line
    #load and parse Json
    conf = json.loads(jsonStr)
    
    allFeatures = conf['feature']
    categoricalFeatures = conf['categoricalFeature']
```
#Copy and Delete File
```python
    temp = tempfile.NamedTemporaryFile()
    try:
        json.dump(res[0], temp)
        temp.seek(0)
        
        subprocess.check_call(["hadoop","fs","-put","-f",temp.name, output]) 
        subprocess.check_call(["hadoop","fs","-rm",output+"/results.json"])      
        subprocess.check_call(["hadoop","fs","-mv",output+"/"+temp.name.split("/")[2], output+"/results.json"])
        
        print temp.read()
        print 'temp:', temp
        print 'temp.name:', temp.name
    finally:
        # Automatically cleans up the file
        temp.close()
```
