# understanding_Ubuntu

Error 1 :

E: Package 'docker.io' has no installation candidate

Could be due to apt needing to be updated (sudo apt update)
 
Error 2 :

'Fail to fetch' when running "sudo apt update".
Could be a DNS error.
If "ping -c 4 google.com" fails but "ping 8.8.8.8" works → it’s definitely DNS.
Then run the following command to temporarly use Google's DNS.
sudo bash -c 'echo "nameserver 8.8.8.8" > /etc/resolv.conf'
