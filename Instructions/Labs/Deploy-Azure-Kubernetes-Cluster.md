## Lab 1: Deploy Azure Kubernetes Cluster

## Lab scenario

Azure Kubernetes Service (AKS) is a managed Kubernetes service that lets you quickly deploy and manage clusters. In this task, you:

 - Deploy an AKS cluster using the Azure portal.
 - Run a sample multi-container application with a group of microservices and web front ends simulating a retail scenario.

## Lab objectives

In this lab, you will complete the following exercise: 

- Exercise 1: Create an AKS cluster
- Exercise 2: Connect to the cluster
- Exercise 3: Deploy the application
- Exercise 4: Test the application

### Exercise 1: Create an AKS cluster

In this exercise, we set up an Azure Kubernetes Service (AKS) cluster via the Azure portal. We create the AKS resource, configure basic settings such as subscription, resource group, cluster name, and region, and manage node pools by replacing the default with a new one configured with specific settings.

1. On the Azure portal home page, select **Create a resource**.

    ![Screenshot of the Azure portal home page with Create a resource highlighted](../images/cdn-nat-lab1-ex1-g1.png)
  
1. In the search bar, enter **Azure Kubernetes Service aks (1)** and select **azure kubernetes service aks (2)** from the results.

    ![Screenshot of the marketplace search with Azure Kubernetes Service aks typed and the matching suggestion highlighted](../images/cdn-nat-lab1-ex1-g2.png)

    > **Note**: If a **Private Offers are now here** pop-up appears on the **Marketplace** page, select **Close**.

    ![Screenshot of the Private Offers are now here pop-up with the Close button highlighted](../images/cdn-nat-lab1-ex1-g2a.png)

1. From the results, select the **Azure Kubernetes Service (AKS)** tile.

    ![Screenshot of the Marketplace results with the Azure Kubernetes Service (AKS) tile highlighted](../images/cdn-nat-lab1-ex1-g3.png)

1. On the **Azure Kubernetes Service (AKS)** page, ensure **Plan** is set to **Azure Kubernetes Service (AKS) (1)**, then select **Create (2)**.

    ![Screenshot of the Azure Kubernetes Service (AKS) offer page with the Plan list and the Create button highlighted](../images/cdn-nat-lab1-ex1-g3b.png)

1. On the **Basics** tab of **Create Kubernetes cluster**, configure the following options, leave all other settings as default, and select **Next** **(12)**.

    - **Subscription**: Select the available subscription **(1)**.
    - **Resource group**: Select **<inject key="resourcegroup" enableCopy="false"/>** **(2)**.
    - **Cluster preset configuration**: Select `Dev/Test` **(3)**.
    - **Kubernetes cluster name**: Enter **myAKSCluster-<inject key="DeploymentID"  enableCopy="false"/>** **(4)**.
    - **Region**: **<inject key="region"  enableCopy="false"/>** **(5)**.
    - **Fleet Manager**: Select `None` **(6)**.
    - **Availability zones**: Ensure it shows `None` **(7)**.
    - **AKS pricing tier**: Select `Free` **(8)**.
    - **Kubernetes Version**: Leave it to `default` version **(9)**.
    - **Node security channel type**: Select **Node image** **(10)**.
    - **Authentication and authorization**: Leave the setting set to `Local accounts with Kubernetes RBAC` **(11)**.

        ![Screenshot of the Basics tab with subscription, resource group, preset, cluster name, region, Fleet Manager and availability zones highlighted](../images/cdn-nat-lab1-ex1-g4.png)

        ![Screenshot of the Basics tab with pricing tier, Kubernetes version, node security channel type, authentication and the Next button highlighted](../images/cdn-nat-lab1-ex1-g5.png)

1. On the **Node pools** tab, select the **agentpool** **(1)** node pool, and then select **Delete** **(2)**.

    ![Screenshot of the Node pools tab with the agentpool row and the Delete button highlighted](../images/cdn-nat-lab1-ex1-g6.png)
  
1. In the **Node pools** tab, select **Add node pool (1)** and choose **Add a Virtual Machine Scale Set node pool (2)**.

    ![Screenshot of the Add node pool menu with Add a Virtual Machine Scale Set node pool highlighted](../images/cdn-nat-lab1-ex1-g7.png)

1. On the **Basics** tab of the **Add a node pool** page, enter the following details:

    - **Node pool name**: Enter `nplinux` **(1)**.
    - **Mode**: Select `System` **(2)**.
    - **OS SKU**: Ensure `Ubuntu Linux` is selected **(3)**.
    - **Availability zones**: Open the list and clear **Zone 1**, **Zone 2**, and **Zone 3** so that the field shows `None` **(4)**.
  
        ![Screenshot of the Add a node pool page with node pool name, System mode, OS SKU and availability zones highlighted](../images/cdn-nat-lab1-ex1-g8.png)
  
1. On the **Add a node pool** page, under **Node size**, select **Choose a size**.

    ![Screenshot of the Node size field with the Choose a size link highlighted](../images/cdn-nat-lab1-ex1-g9.png)

1. In the **Select a VM size** pane, enter **D2s_v3 (1)** in the search bar, expand **D-Series v3 (2)**, select **D2s_v3 (3)**, and then click **Select (4)**.

    ![Screenshot of the Select a VM size pane with the search text, D-Series v3 group, D2s_v3 row and Select button highlighted](../images/cdn-nat-lab1-ex1-g10.png)

1. On the **Add a node pool** page, under **Scale method**, ensure **Autoscale - Recommended (1)** is selected, and then select **Add (2)**.

    ![Screenshot of the Scale method options with Autoscale and the Add button highlighted](../images/cdn-nat-lab1-ex1-g11.png)

1. On the **Node pools** tab, verify that the **nplinux** node pool is listed, and then select the **Monitoring** tab.

    ![Screenshot of the Node pools tab showing the nplinux node pool with the Monitoring tab highlighted](../images/cdn-nat-lab1-ex1-g12.png)

1. On the **Monitoring** tab, scroll down to **Alerts**, clear **Enable recommended alert rules (1)**, and then select **Review + create (2)**.

    > **Note**: The recommended alert rules are now selected by default. The lab environment does not allow them, so validation fails if you leave this option selected.

    ![Screenshot of the Alerts section with Enable recommended alert rules cleared and the Review + create button highlighted](../images/cdn-nat-lab1-ex1-g12b.png)

1. On the **Review + create** tab, wait for validation to finish, verify the configuration, and then select **Create**.

    ![Screenshot of the Review + create tab with the Create button highlighted](../images/cdn-nat-lab1-ex1-g13.png)

    > **Note**: The Deployment will take 5 to 10 minutes to create the AKS cluster, so you can proceed to the next exercise.

### Exercise 2: Connect to the Cluster

In this exercise, we connect to an AKS cluster. We start by opening the Cloud Shell in the Azure portal, selecting PowerShell, and setting up a storage account if necessary. We then configure the connection to our Kubernetes cluster and verify it by checking the cluster nodes to ensure they are ready.

1. In the Azure portal, select the **Cloud Shell** icon on the top toolbar.

      ![Screenshot of the Azure portal toolbar with the Cloud Shell icon highlighted](../images/a-sql-g2.png)

1. In the **Welcome to Azure Cloud Shell** dialog, select **PowerShell**.

      ![Screenshot of the Welcome to Azure Cloud Shell dialog with PowerShell highlighted](../images/a-sql-g3.png)

1. In the **Getting started** dialog, select **Mount storage account (1)**, choose the available subscription under **Storage account subscription (2)**, and then select **Apply (3)**.

      ![Screenshot of the Getting started dialog with Mount storage account, the subscription list and Apply highlighted](../images/a-sql-g4.png)

1. In the **Mount storage account** dialog, select **I want to create a storage account (1)**, and then select **Next (2)**.

      ![Screenshot of the Mount storage account dialog with I want to create a storage account and Next highlighted](../images/a-sql-g5.png)

1. In the **Create storage account** dialog, provide the following details, and then select **Create (5)**.

      - **Resource group (1)**: Select the **<inject key="resourcegroup" enableCopy="false"/>**  Resource group.
      - **Region (2)**: **<inject key="region"  enableCopy="false"/>**.
      - **Storage account name (3)**: Enter the name as **storage<inject key="DeploymentID"  enableCopy="false"/>** .
      - **File share (4)**: Enter `blob` 

        ![Screenshot of the Create storage account dialog with resource group, region, storage account name, file share and Create highlighted](../images/a-sql-g6.png)

1. Configure `kubectl` to connect to your Kubernetes cluster using the `Import-AzAksCredential` cmdlet. This command downloads credentials and configures the Kubernetes CLI to use them.

      ```
      Import-AzAksCredential -ResourceGroupName <resourcegroupname> -Name <myAKSClustername>
      ```

      > **Note**: Replace `<resourcegroupname>` with **<inject key="resourcegroup" enableCopy="true"/>**  and `<myAKSClustername>` with **myAKSCluster-<inject key="DeploymentID"  enableCopy="true"/>**.

1. When prompted **Do you want to import the Kubernetes config?**, type `y` and press **Enter**.

      ![Screenshot of Cloud Shell with the Import-AzAksCredential confirmation answered with y](../images/create-aks-powershell-connect.png)

1. Verify the connection to your cluster using `kubectl` to return the cluster nodes.

      ```
      kubectl get nodes
      ```

      > The following example output shows the nodes in the **nplinux** node pool. Because the node pool uses autoscale, you may see one or two nodes. Make sure the status of each node is **Ready**; a newly added node can show **NotReady** for a minute or two.

      ![Screenshot of the kubectl get nodes output with the nodes in Ready status](../images/cdn-nat-lab1-ex1-g14.png)

### Exercise 3: Deploy the application

In this exercise, we deploy an application to an AKS cluster using a Kubernetes manifest file. To deploy the application, you use a manifest file to create all the objects required to run the AKS Store application. A Kubernetes manifest file defines a cluster's desired state, such as which container images to run. The manifest includes the following Kubernetes deployments and services:

![Diagram of the AKS Store application architecture](../images/aks-store-architecture.png)

- **Store front**: Web application for customers to view products and place orders.
- **Product service**: Shows product information.
- **Order service**: Places orders.
- **Rabbit MQ**: Message queue for an order queue.

1. Create a file named `aks-store-quickstart.yaml` and open it in the Cloud Shell editor by running the command below.

    ```
    code aks-store-quickstart.yaml
    ```

1. Copy and paste the following manifest into the editor:

    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: rabbitmq
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: rabbitmq
      template:
        metadata:
          labels:
            app: rabbitmq
        spec:
          nodeSelector:
            "kubernetes.io/os": linux
          containers:
          - name: rabbitmq
            image: mcr.microsoft.com/mirror/docker/library/rabbitmq:3.10-management-alpine
            ports:
            - containerPort: 5672
              name: rabbitmq-amqp
            - containerPort: 15672
              name: rabbitmq-http
            env:
            - name: RABBITMQ_DEFAULT_USER
              value: "username"
            - name: RABBITMQ_DEFAULT_PASS
              value: "password"
            resources:
              requests:
                cpu: 10m
                memory: 128Mi
              limits:
                cpu: 250m
                memory: 256Mi
            volumeMounts:
            - name: rabbitmq-enabled-plugins
              mountPath: /etc/rabbitmq/enabled_plugins
              subPath: enabled_plugins
          volumes:
          - name: rabbitmq-enabled-plugins
            configMap:
              name: rabbitmq-enabled-plugins
              items:
              - key: rabbitmq_enabled_plugins
                path: enabled_plugins
    ---
    apiVersion: v1
    data:
      rabbitmq_enabled_plugins: |
        [rabbitmq_management,rabbitmq_prometheus,rabbitmq_amqp1_0].
    kind: ConfigMap
    metadata:
      name: rabbitmq-enabled-plugins
    ---
    apiVersion: v1
    kind: Service
    metadata:
      name: rabbitmq
    spec:
      selector:
        app: rabbitmq
      ports:
        - name: rabbitmq-amqp
          port: 5672
          targetPort: 5672
        - name: rabbitmq-http
          port: 15672
          targetPort: 15672
      type: ClusterIP
    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: order-service
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: order-service
      template:
        metadata:
          labels:
            app: order-service
        spec:
          nodeSelector:
            "kubernetes.io/os": linux
          containers:
          - name: order-service
            image: ghcr.io/azure-samples/aks-store-demo/order-service:latest
            ports:
            - containerPort: 3000
            env:
            - name: ORDER_QUEUE_HOSTNAME
              value: "rabbitmq"
            - name: ORDER_QUEUE_PORT
              value: "5672"
            - name: ORDER_QUEUE_USERNAME
              value: "username"
            - name: ORDER_QUEUE_PASSWORD
              value: "password"
            - name: ORDER_QUEUE_NAME
              value: "orders"
            - name: FASTIFY_ADDRESS
              value: "0.0.0.0"
            resources:
              requests:
                cpu: 1m
                memory: 50Mi
              limits:
                cpu: 75m
                memory: 128Mi
          initContainers:
          - name: wait-for-rabbitmq
            image: busybox
            command: ['sh', '-c', 'until nc -zv rabbitmq 5672; do echo waiting for rabbitmq; sleep 2; done;']
            resources:
              requests:
                cpu: 1m
                memory: 50Mi
              limits:
                cpu: 75m
                memory: 128Mi
    ---
    apiVersion: v1
    kind: Service
    metadata:
      name: order-service
    spec:
      type: ClusterIP
      ports:
      - name: http
        port: 3000
        targetPort: 3000
      selector:
        app: order-service
    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: product-service
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: product-service
      template:
        metadata:
          labels:
            app: product-service
        spec:
          nodeSelector:
            "kubernetes.io/os": linux
          containers:
          - name: product-service
            image: ghcr.io/azure-samples/aks-store-demo/product-service:latest
            ports:
            - containerPort: 3002
            resources:
              requests:
                cpu: 10m
                memory: 64Mi
              limits:
                cpu: 100m
                memory: 128Mi
    ---
    apiVersion: v1
    kind: Service
    metadata:
      name: product-service
    spec:
      type: ClusterIP
      ports:
      - name: http
        port: 3002
        targetPort: 3002
      selector:
        app: product-service
    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: store-front
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: store-front
      template:
        metadata:
          labels:
            app: store-front
        spec:
          nodeSelector:
            "kubernetes.io/os": linux
          containers:
          - name: store-front
            image: ghcr.io/azure-samples/aks-store-demo/store-front:latest
            ports:
            - containerPort: 8080
              name: store-front
            env:
            - name: VUE_APP_ORDER_SERVICE_URL
              value: "http://order-service:3000/"
            - name: VUE_APP_PRODUCT_SERVICE_URL
              value: "http://product-service:3002/"
            resources:
              requests:
                cpu: 1m
                memory: 200Mi
              limits:
                cpu: 1000m
                memory: 512Mi
    ---
    apiVersion: v1
    kind: Service
    metadata:
      name: store-front
    spec:
      ports:
      - port: 80
        targetPort: 8080
      selector:
        app: store-front
      type: LoadBalancer
    ```

      ![Screenshot of the Cloud Shell editor showing the aks-store-quickstart.yaml manifest](../images/cdn-nat-lab1-ex1-g15.png)

1. **Save** the file by pressing **Ctrl+S** and close the file.

1. Deploy the application using the `kubectl apply` command and specify the name of your YAML manifest:

    ```console
    kubectl apply -f aks-store-quickstart.yaml
    ```

    The following example output shows the deployments and services:

    ```output
    deployment.apps/rabbitmq created
configmap/rabbitmq-enabled-plugins created
    service/rabbitmq created
    deployment.apps/order-service created
    service/order-service created
    deployment.apps/product-service created
    service/product-service created
    deployment.apps/store-front created
    service/store-front created
    ```

      ![Screenshot of the kubectl apply output listing the created deployments, config map and services](../images/cdn-nat-lab1-ex1-g16.png)

### Exercise 4: Test the application

In this exercise, we test the deployed AKS application by ensuring it is running properly. First, we check the status of the pods to confirm they are running. Next, we monitor the service to get the public IP address of the storefront application. Once the public IP is available, we open a web browser to this IP address to access and view the store app in action. When the application runs, a Kubernetes service exposes the application's front end to the internet. This process can take a few minutes to complete.

1. Check the status of the deployed pods using the `kubectl get pods` command. Make sure all pods are `Running` before proceeding.

    ```console
    kubectl get pods
    ```

    ![Screenshot of the kubectl get pods output with all four pods Running](../images/cdn-nat-lab1-ex1-g17.png)

1. Check for a public IP address for the storefront application. Monitor progress using the `kubectl get service` command with the `--watch` argument.

    ```azurecli
    kubectl get service store-front --watch
    ```

    The **EXTERNAL-IP** output for the `store-front` service initially shows as *pending*:

    ```output
    NAME          TYPE           CLUSTER-IP    EXTERNAL-IP   PORT(S)        AGE
    store-front   LoadBalancer   10.0.100.10   <pending>     80:30025/TCP   4h4m
    ```

    Once the **EXTERNAL-IP** address changes from *pending* to an actual public IP address, use `CTRL-C` to stop the `kubectl` watch process.

      ![Screenshot of the kubectl get service output with the store-front external IP address highlighted](../images/cdn-nat-lab1-ex1-g18.png)

    The following example output shows a valid public IP address assigned to the service:

    ```output
    NAME          TYPE           CLUSTER-IP    EXTERNAL-IP    PORT(S)        AGE
    store-front   LoadBalancer   10.0.100.10   20.62.159.19   80:30025/TCP   4h5m
    ```

1. Open a web browser to the external IP address of your service to see the store app (**Contoso Pet Store**) in action.

      ![Screenshot of the AKS Store application running in a browser](../images/aks-output1.png)
      
      >**Note:** Browse to the external IP using **http://**, not **https://**.

      >Result: You have deployed an Azure Kubernetes Cluster

## Review
In this lab, you will complete the following tasks:
- Created an AKS cluster
- Connected to the cluster
- Deployed the application
- Tested the application

## You have successfully completed the lab.
