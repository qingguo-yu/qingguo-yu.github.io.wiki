Welcome to the qingguo-yu.github.io wiki!
## Tips in daily work
1. Backup ci jobs on Jenkins: 
`
cd ../../;
find jobs -type f -name "config.xml" -print0 | tar -czvf $WORKSPACE/jobs.tgz --null -T -
`
