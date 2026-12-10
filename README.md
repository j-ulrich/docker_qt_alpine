# Dockerfile: Alpine Qt 6.10

Docker image for building and automated testing of Qt 6 applications.

Image configuration:
- Alpine 3.23
- Python 3.12.16
- Qt 6.10.1
	- qmake6
	- qt6-base-dev
	- qt6-base-dev-tools
	- qt6-documentation-tools
	- qt6-declarative-dev
	- qt6-declarative-dev-tools
	- qt6-image-formats-plugins
	- qt6-l10n-tools
	- qt6-translations-l10n
- GCC/G++ 15.2.0
- CMake 4.1.3
- Qbs 3.1.1 (default profile: qt-6)
- Doxygen 1.13.2
- coverxygen 1.8.2
- gcovr 8.4
- Tags files for Qt 6.10 (to link in Doxygen documentation)
- OpenJDK 21 JRE
- SonarQube Scanner 8.5.0.16571 (located at `/opt/sonar-scanner`)