# SNMP Network Automation

## Project Overview

This Python project automates SNMPv2c configuration
on multiple Cisco Nexus switches using Netmiko.

The objective is to simplify the onboarding of new
SNMP monitoring servers and reduce manual configuration.

## Features

- Automated SSH connections
- JSON-based device inventory
- Secure password input
- SNMP pre-check and post-check
- SNMP community configuration
- SNMP monitoring server configuration
- SNMP trap configuration
- Configuration verification
- Exception handling
- Pre-check and post-check output files

## Technologies

- Python
- Netmiko
- JSON
- Cisco NX-OS
- SNMPv2c

## Installation

pip install -r requirements.txt

## Usage

1. Update the devices.json inventory.
2. Configure the required SNMP parameters.
3. Run the Python script.
4. Enter your username and password.
5. Confirm whether to apply configuration changes.
6. Review the verification results.

## Project Status

This is a network automation demonstration project.
Python syntax validation has been completed.

Live device testing and automated rollback have
not yet been implemented.

All example IP addresses and community strings
are intended for demonstration purposes only.