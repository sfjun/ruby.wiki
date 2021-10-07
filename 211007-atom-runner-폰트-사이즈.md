https://stackoverflow.com/questions/31849774/how-to-change-console-font-size-in-console-in-atom-abbrev1-0-7

Adding 

file - stylesheets - style.less

.atom-runner pre {
 font-size: 1.2em; 
 font-weight: bold; 
} 

into atom-runner.less may make it better

.script-view .line {
  font-size: 14px;
}