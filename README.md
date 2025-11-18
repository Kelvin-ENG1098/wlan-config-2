# WLAN Topology -- Huawei eNSP Project

This repository contains a complete WLAN network topology built and
exported from **Huawei eNSP**.\
The project demonstrates enterprise-grade wireless deployment using
AC/WAC controllers, APs, VLAN segmentation, SSID profiles, radio
profiles, and security configuration.

------------------------------------------------------------------------

## 📁 Project Contents

-   **WLAN.topo** -- The full Huawei eNSP topology file\
-   Layer 2 and Layer 3 switches\
-   Wireless Access Controller (WAC/AC)\
-   Multiple Access Points (APs)\
-   DHCP server components\
-   WLAN SSID and security configurations\
-   Radio profile and power adjustment settings

------------------------------------------------------------------------

## 🔧 Key Features

### 1. Wireless Network Architecture

-   Centralized WAC management\
-   Multiple APs auto-discovered\
-   Enterprise-style deployment

### 2. SSID Configuration

    [WAC1-wlan-ssid-prof-GUEST] security wpa-wpa2 psk pass-phrase Admin

### 3. Radio Optimization

    [WAC1-wlan-radio-2g-prof-GUEST] power auto-adjust enable

### 4. VLAN Segmentation

### 5. DHCP & IP Assignment

------------------------------------------------------------------------

## 🗂 Network Topology Components

-   AGG1-SW (Huawei S5700)\
-   WAC1 (Wireless Access Controller)\
-   Multiple APs\
-   DHCP Server\
-   Client devices

------------------------------------------------------------------------

## 📦 Requirements

-   Huawei eNSP 1.3.0+\
-   VirtualBox\
-   8GB RAM Recommended

------------------------------------------------------------------------

## 🚀 Usage

1.  Clone repository\
2.  Open `WLAN.topo` in eNSP\
3.  Start all devices\
4.  Test SSID connectivity

------------------------------------------------------------------------

## 📄 License

MIT License
