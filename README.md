# Smart Home IoT Ontology

## Project Overview
This project presents a Smart Home Internet of Things (IoT) ontology developed using Protégé and OWL 2.0.

The ontology models the semantic relationships between smart home entities including rooms, devices, users, sensors, actuators, automation rules and events.

Reasoning was performed using HermiT reasoner to infer new knowledge automatically.

---

## Tools Used
- Protégé
- OWL 2.0
- HermiT Reasoner

---

## Main Classes
- SmartHome
- Room
- Device
- Sensor
- Actuator
- User
- Event
- AutomationRule
- SmartRoom

---

## Object Properties
- hasRoom
- ContainsDevice
- LocatedIn
- ControlledBy
- triggers
- performsAction

---

## Reasoning Example
SmartRoom was defined as:

Room AND (ContainsDevice some Sensor)

After executing the reasoner, LivingRoom was automatically inferred as a SmartRoom.

---

## Competency Questions
1. Which rooms belong to MyHome?
2. Which devices are located in LivingRoom?
3. Which devices are controlled by User1?
4. Which sensors trigger events?
5. Which rooms qualify as SmartRoom?

---

## Files Included
- smart-home-ontology.owl
- Project_Report.pdf
- README.md