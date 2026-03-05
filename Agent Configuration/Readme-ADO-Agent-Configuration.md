List of Software Installed
Via Chocolatey
	1. Docker Desktop (v4.44.3)
	2. Node.js (v22.18.0)
	3. Git (v2.51.0)
	4. Python (v3.13.7)
	5. Maven (latest available in Chocolatey)
	6. Yarn (v1.22.22)
	7. Azure CLI (v2.76.0)
	8. curl (optional, latest)
	9. Git Bash (git.install) (optional, version aligns with Git)
	10. kubectl (kubernetes-cli, latest)

Manual/Custom Installs
	11. OpenJDK 24.0.2 (Temurin)
	12. PostgreSQL 17.6 Client (binary installer)
	13. pnpm (installed globally via npm)
	14. kubelogin (latest from GitHub release)

Other Configurations (not software installs)
	• Creates kubeconfig (empty template if not exists)
	• Sets environment variables (JAVA_HOME, MAVEN_HOME, PG_HOME, PATH)
	• Enables Hyper-V feature for Docker
	• Forces system restart

✅ Total software installed: 14
(10 via Chocolatey + 4 via manual/npm/GitHub)