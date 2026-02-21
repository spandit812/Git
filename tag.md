**Two types of tag:** 
1. **lightweight**  
   It  only poins to the commit object but does not maintain the metadata of user information.  
 ```bash
git checkout main
git tag v1.1
```
2. **Annotated**  
It also points to the commit object, along with metadata of user information.  
It requires **-a** in the command as below  
```bash
git checkout main
git tag -a v1.2 -m "annotated tag example"  
```  

**To see details about the commit in the tag:**  
```bash
git show v1.2
```
