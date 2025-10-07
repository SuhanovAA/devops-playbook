# devops-playbook

```bash
sudo apt install wget curl unzip 
wget https://hashicorp-releases.yandexcloud.net/terraform/1.9.2/terraform_1.9.2_linux_amd64.zip && sudo unzip terraform_1.9.2_linux_amd64.zip -d /usr/bin
terraform --version
curl -sSL https://storage.yandexcloud.net/yandexcloud-yc/install.sh | bash
sudo cp ./yandex-cloud/bin/* /usr/bin/
yc init
```

>>> ~/.terraformrc

```
provider_installation {
  network_mirror {
    url = "https://terraform-mirror.yandexcloud.net/"
    include = ["registry.terraform.io/*/*"]
  }
  direct {
    exclude = ["registry.terraform.io/*/*"]
  }
}
```