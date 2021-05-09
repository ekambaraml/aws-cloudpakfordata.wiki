# Deploying OpenShift in AWS Restricted and customer Network

![OpenShift Cluster](https://github.com/ekambaraml/IBM-Cloud-Pak-for-Data/blob/main/images/Screen%20Shot%202021-05-04%20at%201.04.46%20PM.png)

## 1.0 Account setup

  * 1.1 AWS Account setup

  * 1.2 RedHat Subscription

  * 1.3 Cloud Pak for Data entitlement



## 2.0 Bastion Host preparation

  * 2.1 Bastion Host

    This VM will be used installing openshift and cloud pak for data and running the openshift registry mirror for the installation. Configuration: 4 core, 16gb , 1000GB disk with internet access
     ```
     Create Security Group to control access
     # aws ec2 create-security-group --group-name bastion-home-sg --description "Security Group rules for Bastion Host"

     ; Allow ssh(port 22) access
     # aws ec2 authorize-security-group-ingress --group-name bastion-home-sg  --protocol tcp --port 22 --cidr 0.0.0.0/0

     ; Create Key pair and list
     # aws ec2 create-key-pair --key-name cx-eu-key --query 'KeyMaterial' --output text > cx-eu-key.pem
     # aws ec2 describe-key-pairs --key-name "cx-eu-key"

     # Find AWS Linux2 AMI id
     # aws ec2 describe-images --owners amazon --filters 'Name=name,Values=amzn2-ami-hvm-2.0.????????-x86_64-gp2' 'Name=state,Values=available' --output json | jq -r '.Images | sort_by(.CreationDate) | last(.[]).ImageId'

    ; Create Instance
    # aws ec2 run-instances --image-id ami-0d8e27447ec2c8410 --count 1 --security-group-ids _sg-09a0e01a9c94cde4f_  --instance-type c5.xlarge --key-name cx-eu-key --subnet-id <subnet-id>
    # aws ec2 run-instances --image-id ami-0188c0c5eddd2d032 --count 1 --security-group-ids _sg-09a0e01a9c94cde4f_  --instance-type c5.xlarge --key-name cx-eu-key --subnet-id <subnet-id>
    # aws ec2 describe-instances
    # aws ec2 create-tags --resources i-01add53a0b447ea7b --tags Key=Name,Value=cx-bastion
    # chmod 600 /root/.ssh/cx-eu-key.pem
    # ssh -i ~/.ssh/cx-eu-key.pem  ec2-user@<ip address>


    ; Attach volume to an instance
    # aws ec2 create-volume --volume-type gp2 --size 1000  --availability-zone  eu-west-2c
    # aws ec2 attach-volume --volume-id vol-0dcb8be4e0b3679d8 --instance-id i-01add53a0b447ea7b --device /dev/xvdb
    
    ; login to ec2 instance and mount the volume
    # sudo mkfs -t xfs /dev/nvme1n1
    # sudo mkdir /data
    # sudo mount /dev/nvme1n1 /data
    # df -h

    ; Stop and terminate the Bastion
    # aws ec2 stop-instances --instance-ids <i-1234567890abcdef0>
    # aws ec2 terminate-instances --instance-ids <i-1234567890abcdef0>
    ```


  * 2.2 Getting the Installers

     Download and extract the install program for your operating system and place the file in the directory where you will store the installation configuration files.
     ```
     ; Login to the bastion host
     # ssh -i ~/.ssh/cx-eu-key.pem  ec2-user@<ip-address>

     ; Download OCP 4.6.27 installer and cli
     # wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/4.6.27/openshift-client-linux.tar.gz
     # wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/4.6.27/openshift-install-linux.tar.gz
 
     ; Unpack and install
         
     # tar xvf openshift-client-linux.tar.gz
     # cp oc /usr/bin
     # oc version
       Client Version: 4.6.27

     # cp kubectl /usr/bin
     # kubectl  version
       Client Version: version.Info{Major:"1", Minor:"19", GitVersion:"v1.19.0", 
       GitCommit:"7eec1ed62a6d1df3da17e9cf43782141093829a7", GitTreeState:"clean", BuildDate:"2021-04-22T19:35:31Z", 
       GoVersion:"go1.15.7", Compiler:"gc", Platform:"linux/amd64"}


     # tar xvf openshift-install-linux.tar.gz
     # ./openshift-install  version
       ./openshift-install 4.6.27
      built from commit c47fb1296122a601bc578b9251ba1fb3c7dd4fd1
      release image quay.io/openshift-release-dev/ocp-release@sha256:63545e67cc2af126e289de269ad59940e072af68f4f0cb9c37734f5374afeb60

     ```
  * 2.3 Download the OCP pull secrets

    Login to your redhat subscription account and Download or copy your pull secret into bastion host. It is required for setting up registry mirror.

    https://cloud.redhat.com/openshift/install/aws/installer-provisioned
    ![pullsecret](https://github.com/ekambaraml/IBM-Cloud-Pak-for-Data/blob/main/images/ocp-pullsecret.png)

    ; vi pull-secret.txt
    


  * 2.4 Setup Registry Mirror
    
    This is based on the official documentation: Creating a mirror registry for installation in a restricted network. It is just a short wrapper.
    
    ;; /var/lib/containers should be 100GB
    
    ; Install & prepare image registry
    ; find hostname for generating the certificate
    ; hostname -f
    ; ip-xxx-31-13-138.eu-west-2.compute.internal

    ```
    subscription-manager register --auto-attach
    sudo subscription-manager repos --enable=rhel-7-server-extras-rpms
    yum install -y podman

    yum -y install podman httpd-tools
    mkdir -p /var/lib/libvirt/images/mirror-registry/{auth,certs,data}
    openssl req -newkey rsa:4096 -nodes -sha256   -keyout /var/lib/libvirt/images/mirror-registry/certs/domain.key   -x509 -days 365 -subj "/CN=ip-172-31-14-217.eu-west-2.compute.internal" -out /var/lib/libvirt/images/mirror-registry/certs/domain.crt
    cp -v /var/lib/libvirt/images/mirror-registry/certs/domain.crt /etc/pki/ca-trust/source/anchors/
    update-ca-trust
    htpasswd -bBc /var/lib/libvirt/images/mirror-registry/auth/htpasswd admin r3dh4t\!1

    ; Note: Getting podman installed on Amazon linux is currently not working
    ```

    ; Create internal registry service: 
     /etc/systemd/system/mirror-registry.service
     Change REGISTRY_HTTP_ADDR in case you use different network

     ```
     cat - > /etc/systemd/system/mirror-registry.service <<EOF
     [Unit]
     Description=Mirror registry (mirror-registry)
     After=network.target

     [Service]
     Type=simple
     TimeoutStartSec=5m


     ExecStartPre=-/usr/bin/podman rm "mirror-registry"
     ExecStartPre=/usr/bin/podman pull quay.io/redhat-emea-ssa-team/registry:2
     ExecStart=/usr/bin/podman run --name mirror-registry --net host \
       -v /var/lib/libvirt/images/mirror-registry/data:/var/lib/registry:z \  
       -v /var/lib/libvirt/images/mirror-registry/auth:/auth:z \
       -e "REGISTRY_AUTH=htpasswd" \
       -e "REGISTRY_HTTP_ADDR=172.31.14.217:5000" \
       -e "REGISTRY_AUTH_HTPASSWD_REALM=registry-realm" \
       -e "REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd" \
       -e "REGISTRY_COMPATIBILITY_SCHEMA1_ENABLED=TRUE" \
       -v /var/lib/libvirt/images/mirror-registry/certs:/certs:z \
       -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt \
       -e REGISTRY_HTTP_TLS_KEY=/certs/domain.key \
       -e REGISTRY_COMPATIBILITY_SCHEMA1_ENABLED=true \
       quay.io/redhat-emea-ssa-team/registry:2


     ExecReload=-/usr/bin/podman stop "mirror-registry"
     ExecReload=-/usr/bin/podman rm "mirror-registry"
     ExecStop=-/usr/bin/podman stop "mirror-registry"
     Restart=alwaysRestartSec=30

     [Install]
     WantedBy=multi-user.target
     EOF

     ```

     ;; Enable and start mirror registry
     ```
     systemctl enable --now mirror-registry.service
     systemctl status mirror-registry.service
     ```

     ;; Configure firewall for Centos or RHEL
     firewall-cmd --zone=public --permanent --add-port=5000/tcp
     firewall-cmd --reload

     ;; Check registry
     ```
     ; Test by pushing sample image
     podman login -u admin -p r3dh4t\!1 ip-172-31-14-217.eu-west-2.compute.internal:5000
     podman pull busybox
     podman tag docker.io/library/busybox:latest ip-172-31-14-217.eu-west-2.compute.internal:5000/busybox:latest
     podman push ip-172-31-14-217.eu-west-2.compute.internal:5000/busybox:latest


     curl -u admin:r3dh4t\!1  https://ip-172-31-14-217.eu-west-2.compute.internal:5000/v2/_catalog  

     {"repositories":["busybox"]}
     ```

     
     ;; Installing jq

        wget https://github.com/stedolan/jq/releases/download/jq-1.6/jq-linux64
        chmod +x jq-linux64
        sudo cp jq-linux64 /usr/bin/jq

     ;; Create mirror registry pullsecret


     ```
     export OCP_RELEASE=$(oc version -o json  --client | jq -r '.releaseClientVersion')
     export LOCAL_REGISTRY='ip-172-31-14-217.eu-west-2.compute.internal:5000'
     export LOCAL_REPOSITORY='ocp4/openshift4'
     export PRODUCT_REPO='openshift-release-dev'
     export LOCAL_SECRET_JSON='pullsecret.json'
     export RELEASE_NAME="4.6.27"
     export ARCHITECTURE=x86_64
     export RELEASE_NAME="ocp-release"
     oc version -o json  --client | jq -r '.releaseClientVersion'

     oc adm -a ${LOCAL_SECRET_JSON} release mirror --from=quay.io/${PRODUCT_REPO}/${RELEASE_NAME}:${OCP_RELEASE}-${ARCHITECTURE} --to=${LOCAL_REGISTRY}/${LOCAL_REPOSITORY} --to-release-image=${LOCAL_REGISTRY}/${LOCAL_REPOSITORY}:${OCP_RELEASE}-${ARCHITECTURE} --dry-run

     oc adm -a ${LOCAL_SECRET_JSON} release mirror --from=quay.io/${PRODUCT_REPO}/${RELEASE_NAME}:${OCP_RELEASE}-${ARCHITECTURE} --to=${LOCAL_REGISTRY}/${LOCAL_REPOSITORY} --to-release-image=${LOCAL_REGISTRY}/${LOCAL_REPOSITORY}:${OCP_RELEASE}-${ARCHITECTURE}

     ;; For certificate issue
     GODEBUG=x509ignoreCN=0 oc adm -a ${LOCAL_SECRET_JSON} release mirror --from=quay.io/${PRODUCT_REPO}/${RELEASE_NAME}:${OCP_RELEASE}-${ARCHITECTURE} --to=${LOCAL_REGISTRY}/${LOCAL_REPOSITORY} --to-release-image=${LOCAL_REGISTRY}/${LOCAL_REPOSITORY}:${OCP_RELEASE}-${ARCHITECTURE} 


      ;; Create Installer for Mirror Registry
      GODEBUG=x509ignoreCN=0 oc adm release extract -a pullsecret.json --command=openshift-install "${LOCAL_REGISTRY}/${LOCAL_REPOSITORY}:${OCP_RELEASE}-${ARCHITECTURE}"

      ./openshift-install version

      ./openshift-install 4.6.27
      built from commit c47fb1296122a601bc578b9251ba1fb3c7dd4fd1
release image ip-172-31-14-217.eu-west-2.compute.internal:5000/ocp4/openshift4@sha256:63545e67cc2af126e289de269ad59940e072af68f4f0cb9c37734f5374afeb60





## 3.0 Infrastructure provisioning

* 3.1 Networking
  * 3.1.1 VPC
  * 3.1.2 Subnets
  * 3.1.3 Security Groups and Roles
  * 3.1.4 Routes
  * 3.1.5 Gateway
  * 3.1.6 Loadbalancer

* 3.2 Bootstrap
* 3.3 Master
* 3.4 Worker Nodes


## 4.0 OpenShift Install

To use the new mirrored repository to install, add the following section to the install-config.yaml

```
imageContentSources:
- mirrors:
  - <bastion-host-ip>:5000/openshift46
  source: quay.io/openshift-release-dev/ocp-release
- mirrors:
  - <bastion-host-ip>:5000/openshift46
  source: quay.io/openshift-release-dev/ocp-v4.0-art-dev
```

Mirror images to path from above


Added endpoints for the following services (also added a security group that allowed tcp/443 that endpoints are assigned to)

ssh-keygen 
eval "$(ssh-agent -s)"
ssh-add  ~/.ssh/id_rsa

;; Create Manifest
mkdir clusterconfig


4.1 Cluster provisioning
4.2 Bootstrap de-provision


## 5.0 Persistent Storage

## 6.0 OpenShift Internal Registry setup

## 7.0 References