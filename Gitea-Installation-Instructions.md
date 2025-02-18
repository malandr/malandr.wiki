Gitea Installation Instructions
1. Installing Gitea on Linux
Prerequisites
Git Installation: Ensure Git is installed on your system.

bash
Copy
Edit
sudo apt update
sudo apt install git
Create a Git User: Create a system user for running Gitea.

bash
Copy
Edit
sudo adduser \
  --system \
  --shell /bin/bash \
  --gecos 'Git Version Control' \
  --group \
  --disabled-password \
  --home /home/git \
  git
Download and Install Gitea
Download Gitea Binary:

bash
Copy
Edit
wget -O gitea https://dl.gitea.io/gitea/1.18.5/gitea-1.18.5-linux-amd64
chmod +x gitea
Move Binary to a System Path:

bash
Copy
Edit
sudo mv gitea /usr/local/bin/
Configure Gitea
Create Necessary Directories:

bash
Copy
Edit
sudo mkdir -p /var/lib/gitea/{custom,data,log}
sudo chown -R git:git /var/lib/gitea/
sudo chmod -R 750 /var/lib/gitea/
sudo mkdir /etc/gitea
sudo chown root:git /etc/gitea
sudo chmod 770 /etc/gitea
Set Up Systemd Service:

Download the sample systemd unit file:

bash
Copy
Edit
sudo wget https://raw.githubusercontent.com/go-gitea/gitea/main/contrib/systemd/gitea.service -P /etc/systemd/system/
Enable and start the Gitea service:

bash
Copy
Edit
sudo systemctl daemon-reload
sudo systemctl enable --now gitea
Finalize Installation
Access Gitea's web interface by navigating to http://your_domain_or_IP:3000 in your browser. Complete the setup through the web installer. After installation, adjust the permissions of the configuration file for security:

bash
Copy
Edit
sudo chmod 750 /etc/gitea
sudo chmod 640 /etc/gitea/app.ini