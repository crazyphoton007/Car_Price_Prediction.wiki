ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ mkdir ~/.ssh
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ chmod 700 ~/.ssh
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ ssh-keygen -t rsa -b 4096 -C "vikasdeep.shukla.ext@bayer.com"
Generating public/private rsa key pair.
Enter file in which to save the key (/home/ubuntu/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/ubuntu/.ssh/id_rsa
Your public key has been saved in /home/ubuntu/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:LefclBz4nTUly3bVb9WB1GltiPXjw/i34miZFjUrB2k vikasdeep.shukla.ext@bayer.com
The key's randomart image is:
+---[RSA 4096]----+
|            .+=oO|
|           ..o.BO|
|          . o =+*|
|         . E B++=|
|        S + B.== |
|         = = o. .|
|          o B  ..|
|           =..  o|
|          o..... |
+----[SHA256]-----+


ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ eval "$(ssh-agent -s)"
Agent pid 74121

ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ ssh-add ~/.ssh/id_rsa
Identity added: /home/ubuntu/.ssh/id_rsa (vikasdeep.shukla.ext@bayer.com)
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ cat ~/.ssh/id_rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDG30lztNW2yoAeGjMwGSuULiLM8SZ05w2nR3dtsOtGM6ZQYQle6HioFGR7RCCHRa14/O57Mrn1rycaXnNJcF9YSKGbXMMfuxM03DPzI/5vH0e7+9jUTsfFFt3JlII9AawwbDFj4DUNonUHZNWO45oqxohm3HK0ua/BwBYmJ0KLDZBqg9RTg9pK3TUiOH7EGCaprkbBs/nlpdSl+9bQ2VOdaO7bg1uOd/I4PDflifRubdcDvA58FQcI4hspU8O4gvSPyOMzUWZ5UFzI6RrhBw0WvYCXZoGQxIclw3q9h1xoaQ0OPgtKdpXcOaTtX9ROuaCsDA7fZBByK30ZNaPPCVFVoRr2lKU05DWVGy8iXZOaFMmfdgC/ksr0G1MfpcU2/EOgaJ/h6M/0IC61PadyiV7541+VmtllRD9I7QtRUyStUY1078tMzFfwhEh8eB67mqFcoik8bPRtWmpqMA8K3uPA4Z4T9CXwYr2bNXD1xkD3nUL7AQei9AvlYXwP4UlIbljnN/bY42Yd08rcVty3ig0QQz/nX0Ftxixfq019iEgCsCNLofUZpalzBC4JFnGn+fkomoN6vWpztq+CCQegg15CM5Fwj66gM0YxNnCTn7Zsl8gYEvy6K7gkLnSrDbITvKeT6Sd0IQhAxNxiTXGxEgiqgnXlhnr68YZWBJqnkJAlCQ== vikasdeep.shukla.ext@bayer.com
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ git remote set-url origin git@github.com:bayer-int/REPOSITORY.git
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ ssh -T git@gitgithub.com
ssh: connect to host gitgithub.com port 22: Connection timed out
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ ssh -T git@gitgithub.com
ssh: connect to host gitgithub.com port 22: Connection timed out
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$

