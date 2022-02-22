# git

## 检出分支
- 检出远程分支
    ```
    git checkout -b release origin/release
    ```
## 标签tag
- 查看tag
    ```
     git tag
    ```
- 添加tag
    ```perl
     git tag v1.1.0
     git push --tags
    ````
- 删除tag
    ```perl
     git tag -d v1.1.1
     git push origin :refs/tags/v1.1.1
    ```
## 版本回退
1. 查看log
    ```perl
     git log --pretty=oneline
    ``` 
1. reset head
    ```perl
     git reset --hard 45ab25eaf2f28a72e57c4022a77d5727e9fbe99e
    ``` 
1. push到远程
    ```perl
     git push -f
    ``` 

