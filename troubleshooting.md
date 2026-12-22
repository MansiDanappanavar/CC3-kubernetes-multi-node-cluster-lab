# Kubernetes Lab – Troubleshooting Guide

This document describes common issues that may occur while setting up and working with a Kubernetes cluster using Kind on macOS.

## 1. Docker Daemon Not Running

**Problem:** Docker commands fail or Docker cannot connect to the Docker Engine.

**Possible cause:** Docker Desktop is not running or the Docker Engine has not finished starting.

**Solution:**

1. Open Docker Desktop.
2. Wait until the Docker Engine is running.
3. Open Mac Terminal again.
4. Verify using:

```bash
docker version
```

## 2. Command Not Recognized

**Problem:** Mac Terminal displays an error indicating that a command such as `kubectl` or `kind` is not recognized.

**Possible cause:** The required tool is not installed or the terminal has not refreshed its PATH environment.

**Solution:**

1. Verify that the required tool is installed.
2. Close and reopen Terminal.
3. Check the installation using:

```bash
kubectl version --client
kind version
```

4. If the command is still not recognized, check the executable location and PATH configuration.

## 3. Docker Desktop Startup Issues

**Problem:** Docker Desktop fails to start or cannot initialize the Docker Engine.

**Possible cause:** Docker Desktop may have encountered a startup issue, insufficient system resources, or an installation problem.

**Solution:**

1. Open Docker Desktop.
2. Check whether Docker displays any startup errors.
3. Restart Docker Desktop.
4. Ensure that sufficient system resources are available.
5. Run the following command to verify Docker connectivity:

```bash
docker info
```

## 4. Kubernetes Nodes Not Ready

**Problem:** One or more Kubernetes nodes show a `NotReady` status.

**Possible cause:** The cluster may still be initializing or a node component may not be ready.

**Solution:**

1. Wait for the cluster to finish starting.
2. Check node status again:

```bash
kubectl get nodes
```

3. Inspect the node details:

```bash
kubectl describe nodes
```

4. If the issue continues, inspect the cluster and Docker containers before considering recreation of the cluster.

## 5. ImagePullBackOff

**Problem:** An application Pod displays the `ImagePullBackOff` status.

**Possible cause:** Kubernetes is unable to retrieve the requested container image.

**Solution:**

1. Check the Pod details:

```bash
kubectl describe pod <pod-name>
```

2. Inspect the events for image-pull errors.
3. Verify the image name and network connectivity.
4. Ensure Docker Desktop is running.

## 6. YAML Parsing Errors

**Problem:** Kind or Kubernetes reports an error while reading a YAML configuration file.

**Possible cause:** Incorrect indentation, invalid YAML syntax, or incorrect configuration values.

**Solution:**

1. Open the YAML file.
2. Check indentation and spacing.
3. Verify that the configuration structure and values are correct.
4. Save the file and retry the relevant command.

## 7. Terminal Command Issues

**Problem:** Commands from the lab procedure fail when executed in Mac Terminal.

**Possible cause:** Incorrect command syntax, missing tools, an incorrect file path, or an environment configuration issue.

**Solution:**

1. Ensure that commands are entered correctly.
2. Verify that Docker Desktop is running.
3. Check that Kind and kubectl are installed.
4. Confirm that the current working directory contains the required configuration files.
5. Verify the file path before executing the command.

To check the current directory, use:

```bash
pwd
```

To list the files and folders in the current directory, use:

```bash
ls
```

## 8. General Troubleshooting Checklist

Before running the lab commands, verify the following:

- Docker Desktop is installed and running.
- Kind is installed.
- kubectl is installed.
- macOS Terminal is being used.
- The cluster configuration file is available at the specified path.
- The Kubernetes cluster has finished initializing.
- The required Docker containers are running.

## 9. Reference

This guide provides troubleshooting information for the Kubernetes Multi-Node Cluster Lab performed using macOS, Docker Desktop, Kind, and kubectl.
