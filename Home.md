# cluster-funk

Suppose you are an organization with a lot of data and a lot of data scientists.
Your data is probably scattered across many different databases and you probably
have a lot of models and data processing pipelines operating on that data.
Certain teams are very familiar with certain databases and pipelines, but completely
unaware of others.

Tools like [kubeflow](https://github.com/kubeflow/kubeflow) can help organize
this tangled web of data, pipelines and models and make it easier for teams
to share their work. Workflows are containerized and pushed to a kubernetes
cluster where they can be easily discovered and deployed.

Cluster-funk is similar in the problem it aims to solve, but goes about it in a
more sophisticated way. Fundamentally, we are trying to bring order to a chaotic
jumble of data and operations on that data. In mathematics, there is a powerful
way of organizing such a system, category theory.

(insert hand-wave-y non-scary intro to category theory)

Our tangled mess can be represented as a category by viewing datasets
as objects and pipelines/models as arrows.
...