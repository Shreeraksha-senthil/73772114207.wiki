# ASSIGNMENT-02

## Q1: Configuration Management | Ansible 

## 1.Download and Install Ansible in the Ubuntu VM

STEP 1: In the Ubuntu virtual machine, open a terminal.

STEP 2: Restart the package index.

        sudo apt update

STEP 3: Install Ansible.

        sudo apt install ansible

![WhatsApp Image 2023-12-22 at 21 30 42_0b33385f](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/c9729577-a4bc-4e5c-948c-1ea75da599f2)

![WhatsApp Image 2023-12-22 at 21 30 43_8fa8335b](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/f574a642-1b46-44b0-a196-d84b2774cc67)

## 2.Write an Ansible Playbook

STEP 1: Create a new file named ansible_playbook.yml.

        touch ansible_playbook.yml

STEP 2: Open the file in a text editor.

        vi ansible_playbook.yml

STEP 3: Add the following content to the file

a. Create a file named Registration_Number.txt 

b. Create a file named Registration_Number

c. Install the package called tree

STEP 4: Sample Code for the content

        ---
        - name: Perform Tasks
        hosts: localhost
        tasks:
        - name: Create Registration_Number.txt file
        file:
        path: ~/Registration_Number.txt
        state: touch

        - name: Create Registration_Number directory
        file:
        path: ~/Registration_Number
        state: directory

        - name: Install the tree package
        apt:
        name: tree
        state: present

STEP 5: Save and exit the text editor.



## 3.Commit the Ansible Playbook to GitHub Repo

STEP 1: Add the playbook to the Git repository.

        git add ansible_playbook.yml

STEP 2: Commit the changes.

        git commit -m "Add Ansible playbook for required tasks"

STEP 3: Push the changes to GitHub.

        git push origin main  # Replace "main" with your branch name

![WhatsApp Image 2023-12-23 at 19 05 15_11b516f7](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/643ac596-1d41-4e52-8e6c-31bcb778a108)

![WhatsApp Image 2023-12-27 at 20 35 37_9d374f1e](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/89bf82bc-c72e-43a4-be0f-205f4e0847eb)

![WhatsApp Image 2023-12-23 at 22 33 10_4c963bf1](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/895bc1cf-ad9b-45bf-8190-ac77fba12833)


## Q2: Containerization and Orchestration | Docker 

## 1.Download and install Docker in the Ubuntu VM 

STEP 1: Update the package index

        sudo apt update

STEP 2: Install Docker

        sudo apt install docker

STEP 3: Start the Docker service

        sudo systemctl start docker

STEP 4: Enable Docker to start on boot

        sudo systemctl enable docker

![WhatsApp Image 2023-12-24 at 19 06 44_d9eab6cb](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/3b0dab72-330c-4c47-b3de-4abe6b6359ce)


![WhatsApp Image 2023-12-24 at 19 43 43_5f978f96](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/6411892e-bf92-4ffe-bc4f-95f3b014dc6e)

## 2.Create an Account in DockerHub with Personal Email ID 

STEP 1: Launch a browser, then navigate to [DockerHub](https://www.docker.com/products/docker-hub/).

STEP 2: Using your unique email address, click "Sign Up" and follow the on-screen directions to establish an account.

![WhatsApp Image 2023-12-24 at 19 37 24_a9df5468](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/cd22ade6-fd8b-472f-874c-343ad0561b61)


## 3.Docker Tasks

STEP 1: Pull the Alpine Image.

        # Pull the Alpine image from DockerHub
        docker pull alpine

STEP 2: Tag the Alpine Image with Your Register Number.

        # Tag the Alpine image with your register_number
        docker tag alpine YOUR_DOCKERHUB_USERNAME/register_number:latest

STEP 3: Replace YOUR_DOCKERHUB_USERNAME with your DockerHub username.

STEP 4: Push the New Image to DockerHub.

        # Push the new image to DockerHub
        docker push YOUR_DOCKERHUB_USERNAME/register_number:latest

![WhatsApp Image 2023-12-27 at 20 46 31_6455ff8a](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/6e479dfb-ae95-4608-95f2-17ee04a4869f)


![WhatsApp Image 2023-12-27 at 20 46 17_00d79b7a](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/a8a64980-0181-4e46-9482-f0c35ef9db0c)


![WhatsApp Image 2023-12-27 at 20 46 05_17282562](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/b3fc2a5d-2c1c-4f7f-a241-24cd323e103d)

## Q3: Prometheus 

## 1.Download and Install Prometheus in the Ubuntu VM

STEP 1: Open a terminal in the Ubuntu VM

        sudo useradd --no-create-home --shell /bin/false prometheus
        sudo mkdir /etc/prometheus
        sudo mkdir /var/lib/prometheus

STEP 2: Download and extract Prometheus

        wget https://github.com/prometheus/prometheus/releases/download/v2.30.3/prometheus-2.30.3.linux-amd64.tar.gz
        tar -xvzf prometheus-2.30.3.linux-amd64.tar.gz

STEP 3: Move Prometheus files to appropriate directories

        sudo mv prometheus-2.30.3.linux-amd64/prometheus /usr/local/bin/
        sudo mv prometheus-2.30.3.linux-amd64/promtool /usr/local/bin/
        sudo mv prometheus-2.30.3.linux-amd64/consoles /etc/prometheus
        sudo mv prometheus-2.30.3.linux-amd64/console_libraries /etc/prometheus

STEP 4: Set ownership of Prometheus directories

        sudo chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus
        sudo chmod -R 775 /etc/prometheus /var/lib/prometheus

STEP 5: Create Prometheus configuration file

        sudo nano /etc/prometheus/prometheus.yml

![WhatsApp Image 2023-12-24 at 22 28 33_33b332dd](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/c2280553-3ec8-4138-a3c7-a8a0dce1c6ae)


![WhatsApp Image 2023-12-24 at 22 28 59_c89a5395](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/67c7892d-5f3b-4f77-aadb-dfc52810d352)


![WhatsApp Image 2023-12-24 at 22 35 33_23e749ff](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/6cf872a9-49aa-424a-b601-9e0aac7e4d0b)

## 2.Configure Prometheus to Scrape Basic Metrics

STEP 1: Edit the prometheus.yml file.

        scrape_configs:
          - job_name: 'ubuntu'
        static_configs:
          - targets: ['localhost:9090']  # Adjust port if necessary

![WhatsApp Image 2023-12-27 at 21 29 55_7f81f4cd](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/b08f7e12-b9f0-47b0-841a-d721f00f5732)

## 3.Confirm Prometheus is Up and Running

STEP 1: Start Prometheus

        sudo prometheus --config.file=/etc/prometheus/prometheus.yml

STEP 2: Check if Prometheus is operational by logging in to the web interface at http://localhost:9090.

![WhatsApp Image 2023-12-24 at 22 35 33_a2aad809](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/9d32101a-1e6c-4143-8ac0-ca30ffd4b54f)


## 4.Check "Targets" Page 

STEP 1: Access the targets section at http://localhost:9090 in the Prometheus web interface.

STEP 2: Make sure the "UP" state is displayed on the ubuntu-metrics target.

![WhatsApp Image 2023-12-25 at 11 43 36_0bd63be4](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/1064bf37-3f14-42be-956b-0b86da87f994)

![WhatsApp Image 2023-12-27 at 21 30 19_6f810c00](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/dbaabe02-9244-4118-9c6c-f52046e339ef)

![WhatsApp Image 2023-12-25 at 11 42 40_6abf65fd](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/5e19f53a-8bb5-44b9-b5d8-51c60a4dbdc6)

## Q4: Grafana 

## 1.Download and Install Grafana in the Ubuntu VM 

STEP 1: Open a terminal in the Ubuntu VM.

STEP 2: Update the package index:

        sudo apt update

STEP 3: Install Grafana.

        sudo apt install -y software-properties-common
        sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
        wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
        sudo apt update
        sudo apt install grafana

STEP 4: Start the Grafana service.

        sudo systemctl start grafana-server

STEP 5: Enable Grafana to start on boot

        sudo systemctl enable grafana-server

![WhatsApp Image 2023-12-27 at 21 48 59_9e732508](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/51489d58-54a7-4f34-8d23-4c968dadc5d1)

![WhatsApp Image 2023-12-27 at 21 49 12_b5e9ab67](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/fd0f95fd-43f6-4727-bbfe-a9072359cbe3)

![WhatsApp Image 2023-12-27 at 21 49 33_75a44967](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/84ae1597-9d98-4d34-b1fa-8ad54d2d535d)

![WhatsApp Image 2023-12-27 at 21 49 46_8f803f0b](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/2bdb1cb9-8031-4a6e-ba46-0750c75a2983)

## 2.Configure Prometheus as a Data Source in Grafana

STEP 1: Launch a browser, then go to http://localhost:3000/.

STEP 2: Enter your Grafana login information (admin/admin by default).

STEP 3: To access "Data Sources," click the gear symbol (⚙️) on the left sidebar, then select "Add your first data source."

STEP 4: From the list, choose Prometheus.

STEP 5: Within the section on HTTP:

a.Enter the URL of the Prometheus server, such as http://localhost:9090.

b.Select "Server (Default)" for access.

STEP 6: To confirm the connection, click "Save & Test".

![WhatsApp Image 2023-12-27 at 21 54 22_40130cb7](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/612c6545-c05f-42fa-9603-38a526e4b8bd)


## 3.Create a Simple Grafana Dashboard

STEP 1: Navigate to the "+" menu on the left sidebar of Grafana and choose "Dashboard."

STEP 2: After selecting Prometheus as the data source, click "Add new panel".

STEP 3: Set up the query to retrieve Prometheus metrics.

STEP 4: Modify the title and visualization type of the panel.

STEP 5: As more panels are required, add them.

STEP 6: To save the dashboard, click "Apply".

![WhatsApp Image 2023-12-25 at 13 44 31_864d7ae4](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/c8ff549a-522d-4d65-a426-836f4fd54449)

![WhatsApp Image 2023-12-25 at 13 45 49_1a7a5993](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/e894a873-f9a8-4d34-a1df-315752f2117a)

![WhatsApp Image 2023-12-25 at 13 45 59_67fe6176](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/98e8ec4e-7eba-4323-b548-5b62a59c53eb)

![WhatsApp Image 2023-12-25 at 13 46 44_f53f5a8e](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/ce4b3353-e8c5-412f-8ca0-efe4221cc432)

![WhatsApp Image 2023-12-25 at 13 48 01_f1fae054](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/ed550c64-b0b1-46dd-8581-555ff0543c2d)

![WhatsApp Image 2023-12-25 at 13 48 27_23090ee7](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/393207bf-7772-4a81-8f7f-78f542de6969)

## Q5: Poster Designing and Presentation

![WhatsApp Image 2023-12-27 at 22 01 39_d3dcc958](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/3b84ce7f-56c7-455e-b31f-d608c413b100)

## Q6: Case Studies of Successful DevOps Implementations

GOOGLE DRIVE LINK: [Click](https://drive.google.com/drive/folders/1eaOVEZWI1OeAglkHUFt153y0TCpNK2rs)

## Q7: LinkedIn Post

LINKEDIN POST: [Click](https://www.linkedin.com/posts/shreeraksha-senthil-kumar-7a2397264_devops-continuouslearning-gratitude-activity-7145825336612511744-36Sl?utm_source=share&utm_medium=member_desktop)

## Q8: Dev.to Post

## 1. Create an Account on Dev.to

STEP 1: Launch your browser and navigate to [Dev.to](https://dev.to/).

STEP 2: Select "Sign Up" to register with your email address or another applicable method.

STEP 3: Give the required information to finish the account creation procedure.

![image](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/726be9b2-39e9-4d8a-a67c-58ddf3f0a888)

## 2.Create a Public Post on Dev.to

Post Link: [Click](https://dev.to/shreeraksha_senthilkumar/exploring-the-power-of-packer-an-enhanced-examining-of-the-marvel-of-infrastructure-automation-1ml5)
