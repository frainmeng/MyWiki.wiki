# git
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
    ```perl
     git log --pretty=oneline
     git reset --hard ${commitId}
     git push -f
    ```
