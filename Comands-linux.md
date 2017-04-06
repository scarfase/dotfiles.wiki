##Open port Iptables
<pre>iptables -I INPUT -p tcp --dport 25 -m state --state NEW -j ACCEPT</pre>

##List rule line number 
<pre>iptables -L INPUT -n --line-numbers</pre>

##Delete rule line 
<pre>iptables -D INPUT 3</pre>

##Save and restart iptables   centos 7
<pre>service iptables save
service iptables restart</pre>

##Open port wirewalld
<pre>firewall-cmd --permanent --zone=public --add-port=80/tcp</pre>

##Reload the firewall to apply changes
<pre>firewall-cmd --reload</pre>

##List open port 
<pre>firewall-cmd --permanent --list-ports</pre>

##Delete open port
<pre>firewall-cmd --permanent --zone=public --remove-port=80/tcp</pre>

##The list of programs listening port
<pre>netstat -natp</pre>

##Process pid 
<pre>ps -aux | grep &lt;PID> </pre>

##Conversion of numbers from binary to octal
<pre>
binary                octal
000                     0
001                     1
010                     2
011                     3	
100                     4
101                     5	
110                     6
111                     7</pre>

##Who in system
<pre>who</pre>

##Editing sudo file 
<pre>visudo</pre>

##Virus check and remove
<pre>clamscan -ri --remove /</pre>

##Update virus base
<pre>freshclam</pre>

##Find file
<pre>find /path -name file1</pre>

##Find text in files
<pre>grep -rl 'find_text' /path</pre>

##Tar unzip
<pre>
tar xvzf archive.tar.gz  -C /path_to_unzip
tar xvjf archive.tar.gz2 -C /path_to_unzip
tar xvjf archive.tar.bz2 -C /path_to_unzip</pre>

##Info about pid
<pre>lsof -p &lt;PID></pre>

##Which user use file
<pre>fuser /path_to_file</pre>

##Which uses the library directory file
<pre>ldd /path_to_file</pre>

##Differences in files
<pre>diff /path_to_file /path_to_file1</pre>

##See file without comments
<pre>cat /path_to_file | grep -v '^#'</pre>

##Info about file
<pre>stat /path_to_file</pre>

##Connect to vrdp
<pre>rdesktop -a 16 -N 1.2.3.4:3389</pre>

##From a user running services
<pre>ps -ef</pre>

##Info about UUID and format partition
<pre>blkid /dev/sd*</pre>

##Format to XFS FS
<pre>mkfs -t xfs -i size=512 /dev/sd*</pre>

##Realese OS
<pre>cat /etc/*release </pre>

##Copy use ssh
<pre>scp user@remote.host:file.txt /some/local/directory</pre>

##Watching the end of a document
<pre>tail -f /path/to/file</pre>

##Delete comments
<pre>egrep -v '^(#|$)' /path/to/file | less</pre>

##View connection on port
<pre>iftop -i venet0:0 -f "dst port 22"</pre>

##Show hardware
<pre>lshw</pre>