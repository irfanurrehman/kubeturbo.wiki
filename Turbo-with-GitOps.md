



## GitOps
GitOps upholds the principle that Git (arguably any similar version control system) is the one and only source of truth. The desired state of the system is stored in this source of truth and some CD pipeline will ensure to sync these desired state configurations in the target system, which in our case is a k8s cluster. If going by very strict GitOps principles, any changes to the desired state should only be made in the source of truth to ensure all changes are fully traceable commits associated with committer information, commit IDs and time stamps

## What does it mean to have GitOps integration with turbo
Turbo is an analysis engine which observes the current state of the system and provides actionable insights to the desired state of the system to continuously drive towards a more optimised state. These actions mean changes requested to the resource specs. Turbo already has capabilities to apply changes directly to the resources that exist in the k8s cluster, for example update the resource values as a result of a resize action. With Gitops however, because there is a CD tool which ensures to sync the desired spec of the resources from the source of truth, the change applied locally by Turbo will be immediately updated back by the CD tool. Also, if the system is managing configurations (ie k8s resource specs) with GitOps, strictly adhering to the principles, the changes should ideally be applied back to the source of truth with full trace of change history. This can also mean that an external approval (think Pull Requests) might also be enforced by the system to complete the change.

An alternative pattern would be that the CD pipeline can enforce a loose sync of the desired state, especially certain dynamic fields, for example resource replicas in a deployment or a replicaset controlled by an autoscaler (aka Turbo or HPA), with the target system. In this particular case, the CD pipeline should be able to take instructions to skip certain sections of the desired spec and let the system itself, or another controller(HPA) or system(Turbo) manage the same. Nevertheless the aim of this integration is to allow Turbo to be able to provide value to the applications managed by these GitOps pipelines by still being able to apply actions and drive the system towards an optimised state.


## Integration points
There are a bunch of CD implementations available which provide a mechanism to have a GitOps pipeline, [ArgoCD](https://argo-cd.readthedocs.io/en/stable/) and [Flux](https://fluxcd.io/) being the most popular ones with k8s. 
While it is almost impossible to have integrations with combination and permutations of each and every tool, CVS systems and usable patterns, we have been able to start building support for the same one step at a time.
For starters, we have already built support for pipelines which use ArgoCD as the CD tool with GitHub or GitLab as the source of truth with ArgoCD configured individually for a cluster. This support as of now works for applications managed as plane resource yamls.

### ArgoCD integration
ArgoCD manages the applications via an application custom resource. This application CR per application is created and managed in the ArgoCD system namespace. Turbo leverages this application resource by auto discovering and representing the same as a business application in its supply chain. From the ArgoCD application Turbo can also understand what resources are managed by it and represents the mapping in its supply chain. 

As an example the following turbo supply chain shows a view scoped to a business application which also selects the relevant managed resources:

<img width="584" alt="image" src="https://user-images.githubusercontent.com/10027921/231159005-5cd5d512-ecc6-4ec5-aa86-032eb975af76.png">


The details of the ArgoCD application looks like below in the ArgoCD UI:

<img width="1828" alt="image" src="https://user-images.githubusercontent.com/10027921/231159477-3eef6c14-688a-4c65-88b3-2c050d218272.png">

Also the detailed resource spec of the ArgoCD application which Turbo uses to discover the details is as below:
```
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  creationTimestamp: "2023-04-11T07:20:22Z"
  generation: 113
  name: gitops-multifile
  namespace: argocd
  resourceVersion: "2248997"
  uid: 9c10f6a5-fbcc-43a8-b04a-976acd29fa6d
spec:
  destination:
    namespace: argocd-test
    server: https://kubernetes.default.svc
  project: default
  source:
    path: gitops-multifile
    repoURL: https://github.com/irfanurrehman/Turbo-ScenarioAsCode.git
    targetRevision: HEAD
  syncPolicy:
    syncOptions:
    - RespectIgnoreDifferences=true
    - PruneLast=true
    - CreateNamespace=true
    - ApplyOutOfSyncOnly=true
```

Turbo also uses the resources section populated by ArgoCD in the status section of the ArgoCD application to understand the details of the resources managed by the application. A snippet of `status.resources` section of the above application is as below:
```
resources:
  - health:
      status: Healthy
    kind: Service
    name: bee
    namespace: argocd-test
    status: Synced
    version: v1
  - group: apps
    health:
      status: Healthy
    kind: Deployment
    name: beekman-change-reconciler
    namespace: argocd-test
    status: Synced
    version: v1
  - group: apps
    health:
      status: Healthy
    kind: Deployment
    name: beekman-one-more
    namespace: argocd-test
    status: Synced
    version: v1
```

Turbo can understand the source of truth details, for example , repo, branch, path, etc. from this ArgoCD application and drive the required change back to the source of truth as a direct commit or via a PR/MR back into the resource yaml stored in the source of truth.

The below Configuration section assumes that the user has ArgoCD installed and active in the cluster also managed by Turbo. Although Turbo will be able to discover most of the details from the ArgoCD applications created to manage the resources, some details, like git credentials will still need to be configured in kubeturbo running in the same cluster. 

### Configurations
#### With plane yamls

The options to be configured in the kubeturbo deployment, if deployed using plane yamls, are listed below. These configurations will be globally used for all ArgoCD apps deployed in that cluster:

```
--git-email string                           The email to be used to push changes to git.
--git-secret-name string                     The name of the secret which holds the git credentials.
--git-secret-namespace string                The namespace of the secret which holds the git credentials.
--git-username string                        The user name to be used to push changes to git.
--git-commit-mode                            The commit mode that should be used for git action executions. One of request|direct. Defaults to direct.
```

An exampe yaml to elaborate the args section is listed below
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kubeturbo-test
....
....      
spec:
  replicas: 1
  selector:
    matchLabels:
      app: kubeturbo-test
  template:
    metadata:
      annotations:
        kubeturbo.io/monitored: "false"
      labels:
        app: kubeturbo-test
    spec:
      containers:
      - args:
        - --turboconfig=/etc/kubeturbo/turbo.config
        - --v=2
        - --kubelet-https=true
        - --kubelet-port=10237
        - --git-email=youremail@gmail.com
        - --git-secret-name=your-github-secret-name
        - --git-secret-namespace=turbo
        - --git-username=yourusername
        - --git-commit-mode=direct
        image: turbonomic/kubeturbo:latest
        imagePullPolicy: Always
        name: kubeturbo-test
        resources: {}
...
...
```
#### With Kubeturbo Operator
Below options will need to be configured in the operator CR spec. These configurations will be globally used for all ArgoCD apps deployed in that cluster:

```
apiVersion: charts.helm.k8s.io/v1
kind: Kubeturbo
metadata:
  name: kubeturbo-sample
spec:
  HANodeConfig:
    nodeRoles: '"master"'
  args:
    kubelethttps: true
    kubeletport: 10250
...
...
  # [ArgoCD integration] The email to be used to push changes to git.
   gitEmail: "youremail@gmail.com"
  # [ArgoCD integration] The username to be used to push changes to git.
   gitUsername: "yourusername"
  # [ArgoCD integration] The name of the secret which holds the git credentials.
   gitSecretName: "your-github-secret-name"
  # [ArgoCD integration] The namespace of the secret which holds the git credentials.
   gitSecretNamespace: "turbo"
  # [ArgoCD integration] The commit mode that should be used for git action executions. One of {request|direct}. Defaults to direct.
   gitCommitMode: "direct"
```

### Fine grained app specific configurations
Its is possible that ArgoCD apps syncing from different sources of truth (for example different github repos) exist in the same cluster. It is also possible that the credential information for different source repos are different. The app specific fine grained configuration provides a mechanism to have different configuration information for different apps. It is achieved via a config custom resource. If using plane old yaml mechanism the user will need to first install the CRD from [here](https://github.com/turbonomic/turbo-gitops/blob/main/config/crd/bases/gitops.turbonomic.io_gitops.yaml).
Once the type definition is available, a configuration could be used as provided in a sample below:
```
apiVersion: gitops.turbonomic.io/v1alpha1
kind: GitOps
metadata:
  name: gitops-sample
spec:
  config:
    - commitMode: direct
      credentials:
        email: test@turbonomic.comm
        secretName: gitops-secret
        secretNamespace: gitops
        username: turbo
      selector: '^turbo.*$'
      whitelist:
        - app-name-1
        - app-name-2
```
This resoure is namespaced and a single, or multiple non conflicting configurations coule be supplied per namespace. If an app is selected as per the whitelist or the selector then the credentails and commitMode listed in the GitOps resource spec will be used instead of the global ones configured in kubeturbo.

### Cluster local resource update
As listed in the section `What does it mean to have GitOps integration with turbo` above, it might be desirable to have Turbo update the resources locally and directly in the cluster, rather then pushing the changes back into the source of truth. There can be multiple reasons for choosing this.
- Security: Users want to minimize the credential and the source of truth access.
- Faster optimisation: The turn around time for the resource to be updated would be bigger if the update has to be made back in the source of truth, simply because of the number of systems involved in the same, and possibility of failures and retries. Turbo should be able to push a commit or a PR back to the git repo. If its a PR an user needs to approve the same. ArgoCD even if running in autosync mode should be able to pull and sync the resource into the cluster. Instead, a resource could simply be updated locally in the cluster.
- Multicluster scenarios: It is possible that an unified app definition is used by multiple clusters, all of them syncing from a base definition. Optimisations from one cluster might not apply to another cluster. If the updates are made back to the source of truth, then the change applies to all the clusters.
- Newer or unsupported tooling in the pipeline: It is possible that Turbo does not have the capability to either understand the pipeline or directly interact with the gitops system.

To use this pattern ArgoCD app could be configured to skip sync of particular fields from the child resources.
`spec.ignoreDifferences` allows to not trigger an out of sync when the cluster local value changes. Please find the details and the examples [here](ignoreDifferences).
`RespectIgnoreDifferences` allows to ignore copying over the original values into the cluster local resources, in case the sync happens because of other field changes as described in ArgoCD documentation [here](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/#respect-ignore-difference-configs).

To utilise this pattern both options need to be used in the ArgoCD applications.
