Fine-tune your own LLM with Federated Learning
==============================================

On the AI4EOSC platform, EOSC ARENA provides two Flower-based applications
for federated fine-tuning of large and small language models (LLMs/SLMs):

* **Flower LLM Server** runs a federated learning server that coordinates clients on separate machines. This tools allows to configure fine-tuning processes from the
  Dashboard, including selecting the model, number of clients, runs, quantization, etc.
* **FlowerTune Simulation** runs a simulated federation on one machine. Use it to test a model, dataset, data partitioning, and training configuration before moving to a distributed deployment.

Choose the simulation to experiment quickly with a shared dataset. Choose the
server when clients need to train on data held on their own machines.

.. note::

   Simulation is for testing only. It does not provide data isolation or privacy guarantees. See :ref:`simulation-mode` before
   using it.


Flower LLM Server
-----------------

The server application runs Flower's **SuperLink**. Each participating
machine runs a **SuperNode** with its own local dataset and connects to the
server. The Dashboard lets you configure the model and training parameters
before starting a run.


Configure and start the server
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Deploy the Flower LLM Server service from the AI4EOSC Dashboard. The service is available in the `AI4EOSC Marketplace <https://marketplace.ai4eosc.eu/>`__., and allows to configure the model, training parameters, and number of clients,
including the following variables:

.. list-table::
   :header-rows: 1

   * - Variable
     - Default
   * - ``NUM_ROUNDS``
     - ``10``
   * - ``MODEL_NAME``
     - ``Qwen/Qwen2.5-0.5B``
   * - ``MODEL_QUANTIZATION``
     - ``4``
   * - ``NUM_EPOCHS``
     - ``3``
   * - ``FRACTION_TRAIN``
     - ``0.2``
   * - ``FRACTION_EVALUATE``
     - ``0.0``

.. figure:: /_static/images/dashboard/configure/llm-fine-tune-server.png
   :alt: AI4EOSC Dashboard configuration for the ARENA Federated LLM Fine-Tuning Server
   :width: 100%

   Configure the federated training options for the LLM server.

#. On the server, install the Flower CLI configuration once, or again after a
   restart if needed, then start the SuperLink:

   .. code-block:: console

      ./install_flwr_config.sh
      ./start_superlink.sh


Connect clients and run federated training
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

On each client machine, create a Python virtual environment, install the
application, and start a SuperNode. Each client must provide its own local
dataset; do not centrally share client datasets.

.. code-block:: console

   python3 -m venv .venv
   source .venv/bin/activate
   pip install -e .
   ./start_supernode.sh fedserver-<DEPLOYMENT_UUID>.<DATA_CENTER>-deployments.cloud.ai4eosc.eu <DATA_PATH> <PORT>

Replace the placeholders with the server route, local dataset path, and a
free local port. Once the clients have connected, start a remote run from the
server container and inspect its status or logs:

.. code-block:: console

   flwr run . remote
   flwr ls remote
   flwr log <RUN_ID>

See the `Flower LLM Server repository
<https://github.com/ai4os/arena-fl-server-llm>`__ and the `Flower LLM client
example <https://github.com/ai4os/arena-fl-client-llm>`__ for implementation
details.


FlowerTune Simulation
---------------------

The simulation application runs the Flower server and all simulated clients
as processes on the same machine, within one ``flwr run`` process. It is
intended for quick experiments before provisioning resources or deploying
clients across separate machines.

Use simulation to check that a model, dataset, LoRA configuration, and
training code work end to end; explore training and aggregation settings; and
get an initial estimate of per-client runtime and resource requirements.
Simulation results are useful for planning, but are not a guarantee of
performance on a distributed deployment.

Configure and launch a simulation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Configure the service from the Dashboard. Provide the training data file
(uploaded to the deployment), base model, training parameters, and a
HuggingFace token if the model requires one. Then open a terminal and launch
the app with streaming output:

.. code-block:: console

   cd arena-fedllm
   flwr run . --stream

By default, the CSV specified by ``DATA_FILE_NAME`` is split into
``num-supernodes`` partitions with `flwr_datasets
<https://flower.ai/docs/datasets/>`__. Each simulated client trains on its
assigned partition. The clients read from the same central dataset, so this
does not model data being privately held by separate clients.


For further details, see the `FlowerTune simulation repository
<https://github.com/ai4os/arena-simulation-fedllm>`__ and the `FlowerTune LLM
example <https://flower.ai/docs/examples/flowertune-llm.html>`__.

.. _simulation-mode:

Simulation mode: important limitations
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Simulation is for local testing, development, and experimentation only. The
server and all simulated clients run on the same machine, and clients receive
random, non-overlapping partitions of the same centrally available dataset.
There is no client data isolation, TLS, or authentication in this mode. Do not
use simulation to validate privacy, security, or data-isolation properties.

For training with data held by separate participants, deploy the server and
run clients on separate machines, using TLS-secured connections and each
client's local data.
