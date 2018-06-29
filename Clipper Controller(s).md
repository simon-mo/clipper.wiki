# Clipper Controller(s)

- All these controllers will be ran in a single event loop. 

## Clipper Controller Manager

- It is itself a controller
- Manages running controllers and schedule new controllers if needed
- Access:
  - SYS

## Container Manager Controller

- Basic Container Manager Controller
- Objective: Keep container orchestrator state in sync with Clipper State
- Access:
  - CORE

## Model GC

- Garbage collect outdated models. 
- Objective: Only newest versioned model replica should exist
- Action: Read the newest version and delete old model container if needed
- Access:
  - CORE

## Model Scheduler

- A trivial "autoscaler": it will deploy a model at some future timestamp
- Objective: Deploy a model at certain time
- Action: Read the specification and deploy new model if needed
- Access:
  - CORE
  - AS

## Metric Configuration Controller

- Sync with prometheus to keep the metrics pipeline align with clipper state
- Object: Update prometheus configuration file as needed
- Action: read cluster state and update config file
- Access:
  - CORE
  - Metrics

