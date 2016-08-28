### Preparation:
#### Building the containers:

    # Plugin Manager:
    hadi@hadi-VirtualBox:~/son-mano-framework$sudo docker build -t registry.sonata-nfv.eu:5000/pluginmanager -f son-mano-pluginmanager/Dockerfile .

    # Specific Manager Registry:
    hadi@hadi-VirtualBox:~/son-mano-framework$sudo docker build -t registry.sonata-nfv.eu:5000/specificmanagerregistry -f son-mano-specific-manager-registry/Dockerfile .
  
### Step-by-step example:
    # 1. (Terminal1) start the Plugin manager container
    hadi@hadi-VirtualBox:~/son-mano-framework$sudo docker run -it --rm --link broker:broker --link mongo:mongo --name pluginmanager registry.sonata-nfv.eu:5000/pluginmanager

    # Output (Terminal1):
    INFO:son-mano-pluginmanger:model:Connected to MongoDB 'sonata-plugin-manager'@mongo:27017
    INFO:son-mano-pluginmanger:model:Cleared DB 'sonata-plugin-manager'
    INFO:son-mano-pluginmanger:interface:Started management REST interface @ http://0.0.0.0:8001
    INFO:son-mano-base:plugin:Starting MANO Plugin: 'son-plugin.SonPluginManager' ...

    # 2. (Terminal2) start Specific Manager Registry container
    hadi@hadi-VirtualBox:~/son-mano-framework$sudo docker run -it --rm --link broker:broker -v '/var/run/docker.sock:/var/run/docker.sock' --name specificmanagerregistry registry.sonata-nfv.eu:5000/specificmanagerregistry

    # Output (Terminal2):
    INFO:son-mano-specific-manager-registry-engine:Connected to Docker host: http+docker://localunixsocket
    INFO:son-mano-base:plugin:Starting MANO Plugin: 'SMR.SpecificManagerRegistry' ...
    DEBUG:son-mano-base:plugin:Waiting for registration (timeout=5) ...
    INFO:son-mano-base:plugin:Plugin registered with UUID: '2dff1bcb-53d9-4dbf-b4f5-59a14a884929'
    DEBUG:son-mano-base:plugin:Received registration ok event.

    # Output (Terminal1):
    INFO:son-mano-pluginmanger:REGISTERED: Plugin(uuid='2dff1bcb-53d9-4dbf-b4f5-59a14a884929', name='SMR.SpecificManagerRegistry', version='v0.01')
    INFO:son-mano-pluginmanger:Broadcasting plugin status update to 'platform.management.plugin.status': {'plugin_dict': {'2dff1bcb-53d9-4dbf-b4f5-59a14a884929': {'version': 'v0.01', 'registered_at': '2016-08-28 12:02:01.438000', 'last_heartbeat_at': 'None', 'name': 'SMR.SpecificManagerRegistry', 'state': 'REGISTERED', 'description': 'Specific Manager Registry', 'uuid': '2dff1bcb-53d9-4dbf-b4f5-59a14a884929'}}, 'timestamp': '2016-08-28 12:02:45.035367'}
    INFO:son-mano-pluginmanger:Broadcasting plugin status update to 'platform.management.plugin.status': {'plugin_dict': {'2dff1bcb-53d9-4dbf-b4f5-59a14a884929': {'version': 'v0.01', 'registered_at': '2016-08-28 12:02:01.438000', 'last_heartbeat_at': '2016-08-28 12:02:45.134000', 'name': 'SMR.SpecificManagerRegistry', 'state': 'REGISTERED', 'description': 'Specific Manager Registry', 'uuid': '2dff1bcb-53d9-4dbf-b4f5-59a14a884929'}}, 'timestamp': '2016-08-28 12:02:45.163095'}

    # 1. (Terminal3) run the fake SLM script for onboarding and instantiation tests
    hadi@hadi-VirtualBox:~/son-mano-framework/son-mano-specific-manager-registry$ sudo python3.4 fake_slm1.py
    
    # Output (Terminal2):
    INFO:son-mano-specific-manager-registry:Onboarding request received for SSM id: ssm1
    DEBUG:son-mano-specific-manager-registry-engine:ssm1 pull: succeeded
    INFO:son-mano-specific-manager-registry:Instantiation request received for SSM id: ssm1
    DEBUG:son-mano-specific-manager-registry-engine:ssm1 instantiation: succeeded
    DEBUG:son-mano-specific-manager-registry:Registration: succeeded ==> '{'ssm1': {'error': None, 'uuid': '79874bc8-75d5-4c69-af3b-f2938760ad44', 'status': 'running', 'name': 'ssm1', 'description': 'description', 'version': '0.0'}}'

    # Output (Terminal3):
    INFO:son-mano-fakeslm:Starting SLM1:...
    INFO:son-mano-fakeslm:Sending onboard request
    INFO:son-mano-fakeslm:Docker container on-boarded
    INFO:son-mano-fakeslm:Sending instantiate request
    INFO:son-mano-fakeslm:instantiation done

    # 1. (Terminal3) run the fake SLM script for updating the SSM
    hadi@hadi-VirtualBox:~/son-mano-framework/son-mano-specific-manager-registry$sudo python3.4 fake_slm2.py

    # Output (Terminal2):
    INFO:son-mano-specific-manager-registry:Update request received for SSM id: ssm1_new
    DEBUG:son-mano-specific-manager-registry-engine:ssm1_new pull: succeeded
    DEBUG:son-mano-specific-manager-registry-engine:ssm1_new instantiation: succeeded
    INFO:son-mano-specific-manager-registry:Waiting for 'ssm1_new' registration ...
    DEBUG:son-mano-specific-manager-registry:Registration: succeeded ==> '{'ssm1_new': {'description': 'description', 'status': 'running', 'name': 'ssm1_new', 'version': '0.1-dev', 'uuid': '1863aff9-c683-4f2b-8ba5-c38749a10ddd', 'error': None}, 'ssm1': {'description': 'description', 'status': 'running', 'name': 'ssm1', 'version': '0.0', 'uuid': '8e57f310-3dd6-4b21-b97c-7745992a4d59', 'error': None}}' 
    DEBUG:son-mano-specific-manager-registry:SSM kill: succeeded
    DEBUG:son-mano-specific-manager-registry:SSM update: succeeded

    #Output (Terminal3):
    INFO:son-mano-fakeslm:Starting SLM2:...
    INFO:son-mano-fakeslm:sending update request
    INFO:son-mano-fakeslm:update done