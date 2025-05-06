Das Projekt verwendet als Cloud-Infrastruktur mehrere Technologien / Dienste von Azure. Diese werden hier kurz aufgelistet und erklärt

# Cosmos-DB 

Die CosmosDB ist eine relationele NoSQL-Datenbank. Sie wurde dafür ausgelegt, mehrere verschiedene Datenmodelle zu unterstützen (z.B MongoDB oder Postgre-SQL). Daten in dieser Datenbank sind als "items" in "containern" in "databases" gespeichert. 

# Azure Function-App

Die Azure Function-App dient als Sammlung sämtlicher Azure Functions. Sie bietet einen Überblick über sämtliche geschriebene Funktionen und ihrer Endpunkte. Sie ist notwendig, um Azure Functions zu deployen und serverless auszuführen. Außerdem kann man über ihr eine Authentifizierung legen und damit sämtliche API-Endpunkte schützen. Mit einem Auto-Deployment ist es möglich, entwickelte Functions direkt aus einem Git-Repo in die Function-App zu übertragen. Anschließend kann man 

# Microsoft Entra External ID (Mandant)

Bei Microsoft Entra External ID handelt es sich um einen Identitätsanbieter von Microsoft. Seine Funktionsweise ist ähnlich zu Azure AD B2C (Was erbarmungslos von Winzigweich ohne Vorwarnung getötet wurde) , dem Vorgänger dieses Anbieters. Man braucht einen Entra External ID Mandanten und eine App-Registrierung (davon die Client-ID) mit geheimen Clientenschlüssel in diesem. Unabhängig davon braucht man ebenfalls einen Benutzerflow. All dies muss man in einer Azure-Anwendung angeben, wenn man für diese eine Authentifizierung einrichtet (und diese auch anbietet). Die Einrichtung von den genannten Elementen kann aber auch bei der Erstellung der Authentifizierung erfolgen und ist nicht zwingend vorher notwendig. 

# IoT-Hub

Das IoT-Hub übernimmt die zentrale Rolle bei der Kommunikation zwischen der Cloud und allen verbundenen Geräten. Die Datenübertragung erfolgt hierbei über MQTT in für jedes Gerät automatisch festgelegte Topics. Mithilfe des Device Twins lassen sich Einstellungen an dessen physischem Zwilling vornehmen. Es ist ebenfalls möglich über Funktionen dierekt auf das Gerät zuzugreifen (wie bei einem RPC).

# Static Web App

Die statische Web App dient der Entwicklung von Web-Apps, die kein serverseitiges Rendering benötigen (in diesem Projekt z.B. mit Vue). Hierbei handelt es sich jedoch nicht um einen herkömmlichen Web-Server. Die API wird über eine serverlose Architektur bereitgestellt (dies ist mit Azure Functions möglich). 

# Azure Python SDK

bliblablub 