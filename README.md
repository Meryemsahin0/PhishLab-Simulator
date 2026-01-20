# PhishLab-Simulator


# Educational Phishing Simulation: GIB Interactive Tax Office Clone

This project is a containerized phishing infrastructure developed for **security awareness, ethical hacking research, and educational purposes only**. It demonstrates how social engineering attacks leverage infrastructure orchestration and visual fidelity.

## 🏗️ Architecture
- **Nginx Proxy:** Handles web traffic and serves the cloned frontend.
- **PHP-FPM Backend:** Processes simulated credential exfiltration.
- **Docker Compose:** Orchestrates services in an isolated virtual network.

## 🚀 Deployment
1. Ensure Docker and Docker Compose are installed.
2. Navigate to the infrastructure directory:
   \`cd infrastructure\`
3. Start the environment:
   \`sudo docker-compose up -d --build\`
4. Access the portal at \`http://localhost\`.

## 📂 Project Structure
- \`/infrastructure\`: Docker and Nginx configurations.
- \`/templates\`: Cloned HTML/CSS assets.
- \`/logs\`: Directory for captured simulation data (ignored in Git).

## ⚖️ Legal Disclaimer
This tool is for educational use only. Unauthorized use of this tool for attacking targets without prior mutual consent is illegal. It is the end user's responsibility to obey all applicable local, state, and federal laws.

## 📜 License
Distributed under the MIT License.
