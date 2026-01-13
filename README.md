# ☁️ Infrastructure as Code with Terraform - AWS

![Terraform](https://img.shields.io/badge/Terraform-v1.5+-623CE4?style=for-the-badge&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Cloud-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📖 Overview

This project demonstrates a foundational **Infrastructure as Code (IaC)** implementation using **Terraform** on AWS. It provisions a secure network architecture and a web server, while employing best practices for state management using a remote backend with S3 and DynamoDB for state locking.

## 🏗️ Architecture

The deployment creates the following AWS resources:

- **VPC**: Custom Virtual Private Cloud for network isolation.
- **Public Subnet**: Hosting the web server with internet access.
- **Internet Gateway (IGW)**: Enabling external connectivity.
- **Security Group**: Firewall rules allowing SSH (Port 22) and HTTP (Port 80) access.
- **EC2 Instance**: `t3.micro` instance launching an Apache Web Server.
- **Remote Backend**: S3 Bucket for state storage and DynamoDB table for state locking.

```mermaid
graph TD
    Client([Client]) --> IGW[Internet Gateway]
    subgraph VPC
        IGW --> RT[Route Table]
        subgraph Public_Subnet
            RT --> SG[Security Group]
            SG --> EC2[EC2 Web Server]
        end
    end
    Terraform[Terraform CLI] -->|State| S3[(S3 Bucket)]
    Terraform -->|Locking| DDB[(DynamoDB Table)]
```

## 🚀 Getting Started

### Prerequisites

- [Terraform](https://www.terraform.io/downloads) (v1.5+)
- [AWS CLI](https://aws.amazon.com/cli/) configured with appropriate credentials.

### Installation

1.  **Clone the repository:**

    ```bash
    git clone <repository-url>
    cd Project_IaC_with_Terraform
    ```

2.  **Initialize Terraform:**
    ```bash
    terraform init
    ```

### Usage

1.  **Plan the deployment:**
    Preview the changes before applying.

    ```bash
    terraform plan
    ```

2.  **Apply the configuration:**
    Provision the infrastructure.

    ```bash
    terraform apply -auto-approve
    ```

3.  **Access the Web Server:**
    After applying, Terraform will output the `web_url`. Open it in your browser.

4.  **Destroy the Infrastructure:**
    Clean up resources to avoid costs.
    ```bash
    terraform destroy -auto-approve
    ```

## 📸 Screenshots & Evidence

Here is the evidence of the successful deployment and configuration.

### Deployment & Console Output

|                             Plan/Apply                              |                             EC2 Console                             |
| :-----------------------------------------------------------------: | :-----------------------------------------------------------------: |
| ![Plan Output](./screenshoots/Screenshot%202026-01-13%20125630.png) | ![EC2 Console](./screenshoots/Screenshot%202026-01-13%20125753.png) |

### Backend Verification

|                             S3 Bucket                              |                       DynamoDB Lock Table                        |
| :----------------------------------------------------------------: | :--------------------------------------------------------------: |
| ![S3 Backend](./screenshoots/Screenshot%202026-01-13%20125904.png) | ![DynamoDB](./screenshoots/Screenshot%202026-01-13%20125953.png) |

### Destruction & Cleanup

|                            Terraform Destroy                            |                           Final State                           |
| :---------------------------------------------------------------------: | :-------------------------------------------------------------: |
| ![Destroy Command](./screenshoots/Screenshot%202026-01-13%20130027.png) | ![Cleanup](./screenshoots/Screenshot%202026-01-13%20130846.png) |

_(Note: The S3 bucket and DynamoDB table may remain (or error on delete) during `destroy` to preserve state history, which is expected behavior)._

## 🛠️ Advanced: Backend Recovery

If you encounter issues with the backend (e.g., deleted lock table), a recovery script is provided:

```bash
./setup_backend.sh
```

This script automates the reconstruction of backend resources and re-migrates the state.

## 📂 Project Structure

```text
.
├── main.tf                 # Core infrastructure (VPC, EC2, SG)
├── variables.tf            # Configuration variables
├── outputs.tf              # Output definitions (IPs, URLs)
├── providers.tf            # AWS Provider & Backend Config
├── backend_resources.tf    # S3 & DynamoDB resources
├── setup_backend.sh        # Backend recovery utility
└── README.md               # Project documentation
```

---

_Created by Valens_
