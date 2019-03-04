# Mesos-DNS 部署
Mesos-dns是 mesos 服务发现工具，能查找app的Ip，端口号以及master，leader等信息。在Apache Mesos 集群中,允许应用程序和服务通过域名系统(DNS)来相互定位。Mesos-DNS 的特点是轻量、无状态,易于部署和维护。Mesos-DNS 将每个集群中正在运行的应用程序的域名转换成IP 地址和端口号。这使得任何链接到集群中运行的服务都可以通过DNS 进行查找。 Mesos-DNS是简单和无状态的，它不需要一致性机制，持久存储或日志复制，因为应用所需的心跳，健康监控或生命周期管理等功能都已经由Master、Agent和框架所提供。Mesos-DNS可以通过使用像Marathon这样的框架来实现容错，可以监控应用程序运行状况并在应用出现故障时重新启动它。Mesos-DNS因故障重新启动时，无需进一步协调它会从Master节点检索最新的应用状态，然后处理DNS请求。可以通过增加Master节点，即可提高可用性并为大规模集群中的DNS请求提供负载均衡。

## Mesos-DNS 安装
Mesos-DNS 可以装在Mesos集群的任意一台机器上，或者是在同一网络的一台专用机器上。为了实现HA，可以在多个master上分别部署mesos-dns 实例。
```
wget https://github.com/mesosphere/mesos-dns/releases/download/v0.6.0/mesos-dns-v0.6.0-linux-amd64
sudo mv mesos-dns-v0.6.0-linux-amd64 /usr/local/bin/
```

接下来，按照链接 http://mesosphere.github.io/mesos-dns/docs/configuration-parameters.html 说明为你的集群创建一个配置文件。可以这样启动Mesos-DNS
```
sudo su
mkdir /etc/mesos-dns
cat > /etc/mesos-dns/config.json << EOF
{
  "zk": "zk://10.101.160.15:2181/mesos",
  "masters": ["10.101.160.15:5050", "10.101.160.16:5050", "10.101.160.17:5050"],
  "refreshSeconds": 60,
  "mesosCredentials": {
    "principal": "admin",
    "secret": "password"
  },
  "mesosAuthentication": "basic",
  "ttl": 60,
  "domain": "mesos",
  "port": 53,
  "externalon": false,
  "timeout": 5
}
EOF

# Create Systemd service
cat > /usr/lib/systemd/system/mesos-dns.service << EOF
[Unit]
Description=Mesos-DNS
After=network.target
Wants=network.target

[Service]
ExecStart=/usr/local/bin/mesos-dns -config=/etc/mesos-dns/config.json
Restart=on-failure
RestartSec=20

[Install]
WantedBy=multi-user.target
EOF

# Start mesos-dns 
systemctl daemon-reload
systemctl start mesos-dns
```


### 设置从节点 
允许Mesos任务使用Mesos-DNS作为主DNS服务，必须在每个从节点上修改文件 /etc/resolv.conf增加新的nameserver。例如，如果多个mesos-dns运行的服务器地址是`10.181.64.11，10.181.64.12，10.181.64.13`， 则应该在每个从节点/etc/resolv.conf开始加上三行nameserver 10.181.64.1X。可以通过运行下面的命令实现：
```
sudo sed -i '1s/^/nameserver 10.181.64.11\n /' /etc/resolv.conf
sudo sed -i '2s/^/nameserver 10.181.64.12\n /' /etc/resolv.conf
sudo sed -i '3s/^/nameserver 10.181.64.13\n /' /etc/resolv.conf
```
这些条目的顺序将确定从节点连接Mesos-DNS实例的顺序。可以通过设置options rotate在nameserver之间选择负载均衡的轮循机制, 如
```
# cat /etc/resolv.conf 
options rotate
nameserver 10.181.64.11
nameserver 10.181.64.12
nameserver 10.181.64.13
```

#### 持久化 /etc/resolv.conf
由于重启后/etc/resolv.conf可能被覆盖，为了持久化，可以在`/etc/sysconfig/network-scripts/ifcfg-lo`中添加dns服务器地址：
```
DNS1=10.181.64.11
DNS2=10.181.64.12
DNS3=10.181.64.13
```


### 验证mesos-dns
我们可以在 marathon 上创建1个应用，比如nginx，然后在从节点应该能获取到对应的dns解析记录
```
nslookup nginx.marathon.slave.mesos
Server:		172.31.23.220
Address:	172.31.23.220#53

Name:	nginx.marathon.slave.mesos
Address: 172.31.27.226
```

# CNI 集成
Mesos 源码中已经有Mesos CNI: https://github.com/apache/mesos/tree/master/src/slave/containerizer/mesos/isolators/network/cni
所以不管是rpm安装或者编译，都会产生cni插件的目录。rpm安装的方式，CNI插件在 `/usr/libexec/mesos`
```
$ ls /usr/libexec/mesos
mesos-cni-port-mapper  mesos-default-executor  mesos-executor  mesos-io-switchboard    mesos-tcp-connect
mesos-containerizer    mesos-docker-executor   mesos-fetcher   mesos-logrotate-logger  mesos-usage
```
但是这些插件依赖于 https://github.com/containernetworking/plugins 官方的二进制。所以我们需要在从节点添加来自于containernetworking的二进制文件，并在 mesos-slave 配置中指定。

```
wget https://github.com/containernetworking/plugins/releases/download/v0.7.4/cni-plugins-amd64-v0.7.4.tgz
tar -xzvf cni-plugins-amd64-v0.7.4.tgz -C /etc/cni
mkdir /etc/cniconf
cat > /etc/cniconf/ucr-default-bridge.conf << EOF
{
  "name": "mesos-bridge",
  "type" : "mesos-cni-port-mapper",
  "excludeDevices" : ["ucr-br0"],
  "chain": "UCR-DEFAULT-BRIDGE",
  "delegate": {
    "type": "bridge",
    "bridge": "ucr-br0",
    "isDefaultGateway": true,
    "forceAddress": false,
    "ipMasq": true,
    "hairpinMode": true,
    "ipam": {
      "type": "host-local",
      "subnet": "172.31.254.0/24",
      "routes": [
      { "dst":
        "0.0.0.0/0" }
      ]
    }
  }
}
EOF
```
配置mesos-slave
```
echo "MESOS_NETWORK_CNI_CONFIG_DIR=/etc/cniconf" >>  /etc/default/mesos-slave
echo "MESOS_NETWORK_CNI_PLUGINS_DIR=/usr/libexec/mesos:/etc/cni" >>  /etc/default/mesos-slave
systemctl daemon-reload
systemctl restart mesos-slave
```

# 安装Istio 组件
分别部署`etcd, apiserver, zipkin`，以应用的形式：
etcd
```
{
  "id": "/etcd",
  "cmd": "/usr/local/bin/etcd -advertise-client-urls=http://0.0.0.0:2379 -listen-client-urls=http://0.0.0.0:2379",
  "cpus": 0.5,
  "mem": 512,
  "disk": 0,
  "instances": 1,
  "acceptedResourceRoles": [
    "*"
  ],
  "container": {
    "type": "DOCKER",
    "docker": {
      "forcePullImage": false,
      "image": "quay.io/coreos/etcd:latest",
      "parameters": [],
      "privileged": false
    },
    "volumes": [],
    "portMappings": [
      {
        "containerPort": 2379,
        "hostPort": 31379,
        "labels": {},
        "name": "etcd",
        "protocol": "tcp",
        "servicePort": 10000
      }
    ]
  },
  "env": {
    "SERVICE_IGNORE": "1"
  },
  "networks": [
    {
      "mode": "container/bridge"
    }
  ],
  "healthChecks": [
    {
      "protocol": "HTTP",
      "path": "/health",
      "portIndex": 0,
      "gracePeriodSeconds": 300,
      "intervalSeconds": 60,
      "timeoutSeconds": 20,
      "maxConsecutiveFailures": 3
    }
  ],
  "labels": {
    "consul": ""
  }
}
```

apiserver
```
{
  "id": "/apiserver",
  "instances": 1,
  "container": {
    "type": "DOCKER",
    "volumes": [],
    "docker": {
      "image": "gcr.io/google_containers/kube-apiserver-amd64:v1.7.3"
    },
    "portMappings": [
      {
        "containerPort": 8080,
        "hostPort": 31080,
        "labels": {
          "VIP_0": "/apiserver:10080"
        },
        "protocol": "tcp"
      }
    ]
  },
  "cpus": 0.3,
  "mem": 640,
  "requirePorts": false,
  "networks": [
    {
      "mode": "container/bridge"
    }
  ],
  "healthChecks": [],
  "fetch": [],
  "constraints": [],
  "cmd": "kube-apiserver --etcd-servers http://etcd.marathon.slave.mesos:31379 --service-cluster-ip-range 10.99.0.0/16 --insecure-port 8080 -v 2 --insecure-bind-address 0.0.0.0",
  "labels": {
    "HAPROXY_GROUP": "external",
    "HAPROXY_0_VHOST": ""
  }
}
```

zipkin
```
{
  "id": "/zipkin",
  "cmd": null,
  "cpus": 1,
  "mem": 1024,
  "disk": 0,
  "instances": 1,
  "acceptedResourceRoles": [
    "*"
  ],
  "container": {
    "type": "DOCKER",
    "docker": {
      "forcePullImage": false,
      "image": "docker.io/openzipkin/zipkin:2.7",
      "parameters": [],
      "privileged": false
    },
    "volumes": [],
    "portMappings": [
      {
        "containerPort": 9411,
        "hostPort": 31767,
        "labels": {},
        "name": "zipkinport",
        "protocol": "tcp",
        "servicePort": 10005
      }
    ]
  },
  "labels": {
    "HAPROXY_GROUP": "external",
    "HAPROXY_0_VHOST": "",
    "consul": ""
  },
  "networks": [
    {
      "mode": "container/bridge"
    }
  ],
  "healthChecks": [
    {
      "protocol": "HTTP",
      "path": "/health",
      "portIndex": 0,
      "gracePeriodSeconds": 300,
      "intervalSeconds": 60,
      "timeoutSeconds": 20,
      "maxConsecutiveFailures": 3
    }
  ]
}
```

Istio 可以在 master 上部署
```
cat > kubeconfig << EOF
apiVersion: v1
clusters:
- cluster:
    server: http://apiserver.marathon.slave.mesos:31080
  name: kubernetes
contexts:
- context:
    cluster: kubernetes
    user: kubernetes-admin
  name: kubernetes
current-context: kubernetes
kind: Config
preferences: {}

docker run -d -p 15010:15010 -p 15007:15007 -p 9093:9093 -v $PWD:/mnt/mesos/sandbox/ hyge/pilot:eds  discovery --httpAddr :15007 --registries Mesos --domain marathon.slave.mesos --mesosVIPDomain marathon.slave.mesos --mesosMaster http://master.mesos:8080 --kubeconfig /mnt/mesos/sandbox/kubeconfig
```


## 部署Pod应用
Istio 部署成功后，即可部署应用。对于需要加入服务网格的服务，需要添加1个 pilot-agent 容器做流量劫持。1个pod例子如下：
```
{
  "environment": {
    "SERVICES_DOMAIN": "marathon.slave.mesos",
    "ENVOY_DEBUG": "debug"
  },
  "labels": {
    "istio": "reviews",
    "version": "v1"
  },
  "id": "/reviews",
  "containers": [
    {
      "name": "reviews",
      "resources": {
        "cpus": 0.2,
        "mem": 1024,
        "disk": 0,
        "gpus": 0
      },
      "endpoints": [
        {
          "name": "http-9080",
          "containerPort": 9080,
          "hostPort": 0,
          "protocol": [
            "tcp"
          ]
        }
      ],
      "image": {
        "kind": "DOCKER",
        "id": "istio/examples-bookinfo-reviews-v1:1.8.0"
      }
    },
    {
      "name": "proxy",
      "resources": {
        "cpus": 0.2,
        "mem": 512,
        "disk": 0,
        "gpus": 0
      },
      "exec": {
        "command": {
          "shell": "chmod +777 /dev/stdout; /usr/local/bin/istio-iptables.sh -p 15001 -u 1337 -m REDIRECT -i '*' -b 9080; iptables -t nat -I ISTIO_OUTPUT -d 172.31.0.0/16 -p tcp -m tcp --dport 5051 -j RETURN; su istio-proxy -c \"/usr/local/bin/pilot-agent proxy --discoveryAddress master.mesos:15010  --domain marathon.slave.mesos --serviceregistry Mesos --serviceCluster reviews-v1 --zipkinAddress zipkin.marathon.slave.mesos:31767 --configPath /var/lib/istio\""
        }
      },
      "image": {
        "kind": "DOCKER",
        "id": "hyge/proxy_debug:0073d41f70fad203b390161760368654a7a8b357"
      }
    }
  ],
  "networks": [
    {
      "name": "mesos-bridge",
      "mode": "container"
    }
  ],
  "scaling": {
    "instances": 1,
    "kind": "fixed"
  },
  "scheduling": {
    "backoff": {
      "backoff": 1,
      "backoffFactor": 1.15,
      "maxLaunchDelay": 3600
    },
    "upgrade": {
      "minimumHealthCapacity": 1,
      "maximumOverCapacity": 1
    },
    "killSelection": "YOUNGEST_FIRST",
    "unreachableStrategy": {
      "inactiveAfterSeconds": 0,
      "expungeAfterSeconds": 0
    },
    "placement": {
      "constraints": [
        {
          "fieldName": "hostname",
          "operator": "LIKE",
          "value": "172.31.17.24"
        }
      ]
    }
  },
  "executorResources": {
    "cpus": 0.1,
    "mem": 32,
    "disk": 10
  },
  "volumes": [],
  "fetch": []
}
```

pilot-agent 的启动脚本主要有两部分：
1. 配置iptables规则将流量转发到15001端口，也就是envoy代理的端口
```
 /usr/local/bin/istio-iptables.sh -p 15001 -u 1337 -m REDIRECT -i '*' -b 9080
```
`istio-iptables.sh` 是官方的脚本，`-b 9080` 说明从端口9080流入的流量将被转发给 envoy，根据应用本身暴露端口不同可以修改，多个端口用`,`隔开。`-u 1337` 是说 uid为1337的用户可以不经过envoy代理，也就是pilot-agent这个进程，它在和pilot-discovery通信的时候，不需要经过envoy。

2.  pilot-agent 启动，这部分就是pilot-agent生成 envoy的各种配置，并启动envoy。

### 部署bookinfo测试
bookinfo的全部例子的json，都可以在https://github.com/harryge00/istio-on-marathon-mesos/tree/master/bookinfo-mesos 找到

```
git clone https://github.com/harryge00/istio-on-marathon-mesos
cd istio-on-marathon-mesos/bookinfo-mesos
curl -d "@details.json" -X POST http://localhost:8080/v2/pods
curl -d "@ratings.json" -X POST http://localhost:8080/v2/pods
curl -d "@reviews.json" -X POST http://localhost:8080/v2/pods
curl -d "@reviews-v2.json" -X POST http://localhost:8080/v2/pods
curl -d "@reviews-v3.json" -X POST http://localhost:8080/v2/pods
curl -d "@productpage.json" -X POST http://localhost:8080/v2/pods
```

然后，就可以获取productpage的hostport，然后在浏览器访问啦。

同目录下的yaml是各种virtualservice规则，可以测试


# Control Ingress Traffic
## Ingress 部署
Ingressgateway 同样以pod的方式部署：
```
{
    "id": "/istio-ingressgateway",
    "labels": {
        "istio": "ingressgateway"
    },
    "environment": {
        "SERVICES_DOMAIN": "marathon.slave.mesos"
    },
    "containers": [
        {
            "name": "istio-ingressgateway",
            "exec": {
                "command": {
                    "shell": "/usr/local/bin/pilot-agent proxy  router  -v  \"2\"  --discoveryRefreshDelay  '1s'   --drainDuration  '45s'  --parentShutdownDuration  '1m0s'  --connectTimeout  '10s' --serviceregistry Mesos --serviceCluster  istio-ingressgateway  --zipkinAddress  zipkin.marathon.slave.mesos:31767 --proxyAdminPort  \"15000\"  --controlPlaneAuthPolicy  NONE  --discoveryAddress  master.mesos:15010"
                }
            },
            "resources": {
                "cpus": 0.2,
                "mem": 512,
                "disk": 0,
                "gpus": 0
            },
            "endpoints": [
                {
                    "name": "http2",
                    "containerPort": 80,
                    "hostPort": 0,
                    "protocol": [
                        "tcp"
                    ]
                },
                {
                    "name": "https",
                    "containerPort": 443,
                    "hostPort": 0,
                    "protocol": [
                        "tcp"
                    ]
                },
                {
                    "name": "tcp",
                    "containerPort": 31400,
                    "hostPort": 0,
                    "protocol": [
                        "tcp"
                    ]
                },
                {
                    "name": "tcp-pilot-grpc-tls",
                    "containerPort": 15011,
                    "hostPort": 0,
                    "protocol": [
                        "tcp"
                    ]
                },
                {
                    "name": "tcp-citadel-grpc-tls",
                    "containerPort": 8060,
                    "hostPort": 0,
                    "protocol": [
                        "tcp"
                    ]
                },
                {
                    "name": "tcp-dns-tls",
                    "containerPort": 853,
                    "hostPort": 0,
                    "protocol": [
                        "tcp"
                    ]
                },
                {
                    "name": "http2-prometheus",
                    "containerPort": 15030,
                    "hostPort": 0,
                    "protocol": [
                        "tcp"
                    ]
                },
                {
                    "name": "http2-grafana",
                    "containerPort": 15031,
                    "hostPort": 0,
                    "protocol": [
                        "tcp"
                    ]
                }
            ],
            "image": {
                "kind": "DOCKER",
                "id": "registry.cn-hangzhou.aliyuncs.com/zmcc-istio/proxy_debug:mesos"
            }
        }
    ],
    "networks": [
        {
            "name": "mesos-bridge",
            "mode": "container"
        }
    ],
    "scaling": {
        "kind": "fixed",
        "instances": 1
    },
    "scheduling": {
        "backoff": {
            "backoff": 1,
            "backoffFactor": 1.15,
            "maxLaunchDelay": 3600
        },
        "upgrade": {
            "minimumHealthCapacity": 1,
            "maximumOverCapacity": 1
        },
        "killSelection": "YOUNGEST_FIRST",
        "unreachableStrategy": {
            "inactiveAfterSeconds": 0,
            "expungeAfterSeconds": 0
        }
    },
    "executorResources": {
        "cpus": 0.1,
        "mem": 32,
        "disk": 10
    }
}
```

ingressgateway和bookinfo启动后，我们可以配置80端口的gateway:

```
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: productpage-gateway
spec:
  selector:
    istio: ingressgateway # use Istio default gateway implementation
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "productpage.example.com"
EOF
```

给gateway配置路由
```
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: productpage-gateway
spec:
  hosts:
  - "productpage.example.com"
  gateways:
  - productpage-gateway
  http:
  - match:
    - uri:
        prefix: /
    - uri:
        prefix: /productpage
    route:
    - destination:
        port:
          number: 9080
        host: productpage.marathon.slave.mesos
EOF
```

## Ingress 访问

首先需要获取ingress pod的 hostIP 以及 host port：
```
# curl localhost:8080/v2/pods/istio-ingressgateway::status
 {
    "id": "/istio-ingressgateway",
    "spec": {
        "id": "/istio-ingressgateway",
        "labels": {
            "istio": "ingressgateway"
        },
        ...
    "status": "STABLE",
    "statusSince": "2019-01-25T02:25:08.892Z",
    "instances": [
        {
            "id": "istio-ingressgateway.instance-6cbf6f2d-2048-11e9-a4ed-560a19cd1873",
            ...
            "agentHostname": "172.31.26.199",  # Host IP
            "agentId": "539c3f6d-bd72-4024-96fb-183d71ec1f27-S576",
           ...
            "networks": [
                {
                    "name": "mesos-bridge",
                    "addresses": [
                        "172.31.254.33"
                    ]
                }
            ],
            "containers": [
                {
                    "name": "istio-ingressgateway",
                    "status": "TASK_RUNNING",
                    "statusSince": "2019-01-25T02:25:08.892Z",
                    "conditions": [],
                    "containerId": "istio-ingressgateway.instance-6cbf6f2d-2048-11e9-a4ed-560a19cd1873.istio-ingressgateway",
                    "endpoints": [
                        {
                            "name": "http2",
                            "allocatedHostPort": 31705 # Host Port
                        },
                        {
                            "name": "https",
                            "allocatedHostPort": 31706
                        },
                        {
                            "name": "tcp",
                            "allocatedHostPort": 31707
                        },
                        {
                            "name": "tcp-pilot-grpc-tls",
                            "allocatedHostPort": 31708
                        },
                        {
                            "name": "tcp-citadel-grpc-tls",
                            "allocatedHostPort": 31709
                        },
                        {
                            "name": "tcp-dns-tls",
                            "allocatedHostPort": 31710
                        },
                        {
                            "name": "http2-prometheus",
                            "allocatedHostPort": 31711
                        },
                        {
                            "name": "http2-grafana",
                            "allocatedHostPort": 31712
                        }
                    ],
                   ...
}
```
http2 的 allocatedHostPort 是 31705, host ip为172.31.26.199。
则我们可以通过 `curl  -HHost:productpage.example.com  172.31.26.199:31705` 来访问productpage

## 浏览器访问Ingress
curl 访问ingress时，通过了在header中加入 `Host:productpage.example.com` 来指定需要ingress导流的后端服务，但是通过浏览器访问后端服务时，指定header是不现实的。所以考虑使用通配符`*`来替换gateway和virtualservice中的`hosts`：
```
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: productpage-gateway
spec:
  selector:
    istio: ingressgateway # use Istio default gateway implementation
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "*"
---
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: productpage-gateway
spec:
  hosts:
  - "*"
  gateways:
  - productpage-gateway
  http:
  - match:
    - uri:
        prefix: /
    - uri:
        prefix: /productpage
    route:
    - destination:
        port:
          number: 9080
        host: productpage.marathon.slave.mesos
EOF
```
之后即可通过 `172.31.26.199:31705` 在浏览器中访问productpage

# jaeger
jaeger 和 zipkin 协议是兼容的。所以只要把原来的zipkin替换成jaeger即可:
```
{
  "id": "/zipkin",
  "cmd": null,
  "cpus": 0.5,
  "mem": 1024,
  "disk": 0,
  "instances": 1,
  "portDefinitions": [],
  "acceptedResourceRoles": [
    "*"
  ],
  "container": {
    "type": "DOCKER",
    "docker": {
      "forcePullImage": false,
      "image": "jaegertracing/all-in-one:1.5",
      "parameters": [],
      "privileged": false
    },
    "volumes": [],
    "portMappings": [
      {
        "containerPort": 9411,
        "hostPort": 31767,
        "labels": {},
        "name": "zipkin",
        "protocol": "tcp",
        "servicePort": 10002
      },
      {
        "containerPort": 16686,
        "hostPort": 0,
        "labels": {},
        "name": "query-http",
        "protocol": "tcp",
        "servicePort": 10005
      },
      {
        "containerPort": 14267,
        "hostPort": 0,
        "labels": {},
        "name": "jaeger-collector-tchannel",
        "protocol": "tcp",
        "servicePort": 10006
      },
      {
        "containerPort": 14268,
        "hostPort": 0,
        "labels": {},
        "name": "jaeger-collector-http",
        "protocol": "tcp",
        "servicePort": 10007
      },
      {
        "containerPort": 5775,
        "hostPort": 0,
        "labels": {},
        "name": "agent-zipkin-thrift",
        "protocol": "udp",
        "servicePort": 10008
      },
      {
        "containerPort": 6831,
        "hostPort": 0,
        "labels": {},
        "name": "agent-compact",
        "protocol": "tcp",
        "servicePort": 10009
      },
      {
        "containerPort": 6832,
        "hostPort": 0,
        "labels": {},
        "name": "agent-binary",
        "protocol": "tcp",
        "servicePort": 10010
      }
    ]
  },
  "env": {
    "COLLECTOR_ZIPKIN_HTTP_PORT": "9411",
    "MEMORY_MAX_TRACES": "50000"
  },
  "healthChecks": [
    {
      "gracePeriodSeconds": 300,
      "ignoreHttp1xx": false,
      "intervalSeconds": 60,
      "maxConsecutiveFailures": 3,
      "path": "/",
      "portIndex": 1,
      "protocol": "HTTP",
      "timeoutSeconds": 20,
      "delaySeconds": 15
    }
  ],
  "networks": [
    {
      "mode": "container/bridge"
    }
  ]
}
```

通过`16686` 对应的hostport，即可访问jaeger UI

# mixer
Mixer 在服务网格中分为两个组件部署：`istio-policy` 和 `istio-telemetry` 。前者负责 check policy，包括限流和黑白名单。后者负责遥测。这样分离可以使两者更好的水平扩展，前者只负责check和quota的api，后者只负责telemetry的API。如果只需要对接prometheus，那么可以只部署 `istio-telemetry`

## istio-policy
如果不需要使用限流和policy check的功能，可以跳过此步骤。
istio-policy 的 json 如下：
```
{
    "id": "/istio-policy",
    "labels": {
        "istio-mixer-type": "policy",
        "istio": "istio-policy"
    },
    "environment": {
        "SERVICES_DOMAIN": "marathon.slave.mesos",
        "GODEBUG": "gctrace=2",
        "POD_NAME": "istio-policy",
        "POD_NAMESPACE": "default"
    },
    "containers": [
        {
            "name": "mixer",
            "exec": {
                "command": {
                    "shell": "/usr/local/bin/mixs server --address unix:///sock/mixer.socket --configStoreURL=k8s:///mnt/mesos/sandbox/kubeconfig --configDefaultNamespace=default --trace_zipkin_url=http://zipkin.marathon.slave.mesos:31767/api/v1/spans"
                }
            },
            "resources": {
                "cpus": 0.5,
                "mem": 1024,
                "disk": 0,
                "gpus": 0
            },
            "endpoints": [
                {
                    "name": "grpc-mixer",
                    "containerPort": 9091,
                    "hostPort": 0,
                    "protocol": [
                        "tcp"
                    ]
                },
                {
                    "name": "grpc-mixer-mtls",
                    "containerPort": 15004,
                    "hostPort": 0,
                    "protocol": [
                        "tcp"
                    ]
                },
                {
                    "name": "http-monitoring",
                    "containerPort": 9093,
                    "hostPort": 0,
                    "protocol": [
                        "tcp"
                    ]
                }
            ],
            "image": {
                "kind": "DOCKER",
                "id": "hyge/mixer_debug:mesosenv",
                "forcePull": true
            },
            "volumeMounts": [
                {
                    "name": "uds-socket",
                    "mountPath": "/sock"
                }
            ],
            "artifacts": [
                {
                    "uri": "https://gist.githubusercontent.com/harryge00/09fed16607a25c47952047d8d7983fe2/raw/3d856e99a9a215c0b5cb0daa4c819745cd35c327/kubeconfig",
                    "extract": true,
                    "executable": false,
                    "cache": false
                }
            ]
        },
        {
            "name": "proxy",
            "exec": {
                "command": {
                    "shell": "/usr/local/bin/pilot-agent proxy --discoveryAddress master.mesos:15010 --serviceCluster istio-policy --domain marathon.slave.mesos --serviceregistry Mesos --templateFile /etc/istio/proxy/envoy_policy_mesos.yaml.tmpl --controlPlaneAuthPolicy NONE"
                }
            },
            "resources": {
                "cpus": 0.5,
                "mem": 1024,
                "disk": 0,
                "gpus": 0
            },
            "image": {
                "kind": "DOCKER",
                "id": "hyge/proxy_debug:mixer",
                "forcePull": true
            },
            "volumeMounts": [
                {
                    "name": "uds-socket",
                    "mountPath": "/sock"
                }
            ]
        }
    ],
    "volumes": [
        {
            "name": "uds-socket"
        }
    ],
    "networks": [
        {
            "name": "mesos-bridge",
            "mode": "container"
        }
    ],
    "scaling": {
        "kind": "fixed",
        "instances": 1
    },
    "scheduling": {
        "backoff": {
            "backoff": 1,
            "backoffFactor": 1.15,
            "maxLaunchDelay": 3600
        },
        "upgrade": {
            "minimumHealthCapacity": 1,
            "maximumOverCapacity": 1
        },
        "killSelection": "YOUNGEST_FIRST",
        "unreachableStrategy": {
            "inactiveAfterSeconds": 0,
            "expungeAfterSeconds": 0
        }
    },
    "executorResources": {
        "cpus": 0.1,
        "mem": 32,
        "disk": 10
    }
}
```

istio-telemetry的json如下：
```
{
    "id": "/istio-telemetry",
    "labels": {
        "istio-mixer-type": "telemetry",
        "istio": "istio-telemetry"
    },
    "environment": {
        "SERVICES_DOMAIN": "marathon.slave.mesos",
        "GODEBUG": "gctrace=2",
        "POD_NAME": "istio-telemetry",
        "POD_NAMESPACE": "default"
    },
    "containers": [
        {
            "name": "mixer",
            "exec": {
                "command": {
                    "shell": "/usr/local/bin/mixs server --address unix:///sock/mixer.socket --configStoreURL=fs:/mnt/mesos/sandbox/kubeconfig --configDefaultNamespace=default --trace_zipkin_url=http://zipkin.marathon.slave.mesos:31767/api/v1/spans"
                }
            },
            "resources": {
                "cpus": 0.5,
                "mem": 1024,
                "disk": 0,
                "gpus": 0
            },
            "endpoints": [
                {
                    "name": "grpc-mixer",
                    "containerPort": 9091,
                    "hostPort": 31131,
                    "protocol": [
                        "tcp"
                    ]
                },
                {
                    "name": "grpc-mixer-mtls",
                    "containerPort": 15004,
                    "hostPort": 31504,
                    "protocol": [
                        "tcp"
                    ]
                },
                {
                    "name": "http-monitoring",
                    "containerPort": 9093,
                    "hostPort": 0,
                    "protocol": [
                        "tcp"
                    ]
                }
            ],
            "image": {
                "kind": "DOCKER",
                "id": "istio/mixer_debug:mesosenv"
            },
            "volumeMounts": [
                {
                    "name": "uds-socket",
                    "mountPath": "/sock"
                }
            ],
            "artifacts": [
                {
                    "uri": "https://gist.githubusercontent.com/harryge00/09fed16607a25c47952047d8d7983fe2/raw/3d856e99a9a215c0b5cb0daa4c819745cd35c327/kubeconfig",
                    "extract": true,
                    "executable": false,
                    "cache": false
                }
            ]
        },
        {
            "name": "proxy",
            "exec": {
                "command": {
                    "shell": "/usr/local/bin/pilot-agent proxy --serviceCluster istio-telemetry --domain marathon.slave.mesos --serviceregistry Mesos --templateFile /etc/istio/proxy/envoy_telemetry_mesos.yaml.tmpl --controlPlaneAuthPolicy NONE"
                }
            },
            "resources": {
                "cpus": 0.5,
                "mem": 1024,
                "disk": 0,
                "gpus": 0
            },
            "image": {
                "kind": "DOCKER",
                "id": "hyge/proxy_debug:mixer",
                "forcePull": true
            },
            "volumeMounts": [
                {
                    "name": "uds-socket",
                    "mountPath": "/sock"
                }
            ]
        }
    ],
    "volumes": [
        {
            "name": "uds-socket"
        }
    ],
    "networks": [
        {
            "name": "mesos-bridge",
            "mode": "container"
        }
    ],
    "scaling": {
        "kind": "fixed",
        "instances": 1
    },
    "scheduling": {
        "placement": {
          "constraints": [
            {
              "fieldName": "hostname",
              "operator": "LIKE",
              "value": "172.31.17.24"
            }
          ]
        },
        "backoff": {
            "backoff": 1,
            "backoffFactor": 1.15,
            "maxLaunchDelay": 3600
        },
        "upgrade": {
            "minimumHealthCapacity": 1,
            "maximumOverCapacity": 1
        },
        "killSelection": "YOUNGEST_FIRST",
        "unreachableStrategy": {
            "inactiveAfterSeconds": 0,
            "expungeAfterSeconds": 0
        }
    },
    "executorResources": {
        "cpus": 0.1,
        "mem": 32,
        "disk": 10
    }
}
```


### istio-policy验证之黑白名单

在验证功能前，需要确保bookinfo已经部署完成，并先创建 CRD(CustomResourceDefinition)。
```
kubectl apply -f https://raw.githubusercontent.com/harryge00/mylinuxrc/master/dcos/istio/install/crd-mixer-policy.yaml 
kubectl apply -f https://raw.githubusercontent.com/harryge00/mylinuxrc/master/dcos/istio/yamls/virtualservice-details-reviews-v2.yaml
```
之后可以创建白名单，允许用户名为alice 和 bob的用户能访问`ratings`这个服务。

```
cat << EOF|kubectl apply -f -
apiVersion: config.istio.io/v1alpha2
kind: listchecker
metadata:
  name: whitelist
spec:
  # providerUrl: ordinarily black and white lists are maintained
  # externally and fetched asynchronously using the providerUrl.
  overrides: ["alice", "bob"]  # overrides provide a static list
  blacklist: false
---
apiVersion: config.istio.io/v1alpha2
kind: listentry
metadata:
  name: appversion
spec:
  value: request.headers["end-user"]
---
apiVersion: config.istio.io/v1alpha2
kind: rule
metadata:
  name: checkversion
spec:
  match: destination.service == "ratings.marathon.slave.mesos"
  actions:
  - handler: whitelist.listchecker
    instances:
    - appversion.listentry
EOF
```
之后，刷新productpage 页面，可以看到星星不显示了。但是登录为`alice` 或者 `bob`，星星就又能显示。


# Citadel
```
{
  "id": "/citadel",
  "cmd": "/usr/local/bin/istio_ca --citadel-storage-namespace=istio-system --grpc-port=8060 --grpc-host-identities=istio-standalone-citadel --self-signed-ca=true --self-signed-ca-org=zmcc-org --self-signed-ca-cert-ttl=24000h --sign-ca-certs=true --workload-cert-ttl=21h --kube-config=/mnt/mesos/sandbox/kubeconfig",
  "cpus": 1,
  "mem": 1024,
  "disk": 0,
  "instances": 1,
  "acceptedResourceRoles": [
    "*"
  ],
  "container": {
    "type": "DOCKER",
    "docker": {
      "forcePullImage": false,
      "image": "michaelbi/citadel-test:1.0.5",
      "parameters": [],
      "privileged": false
    },
    "volumes": [],
    "portMappings": [
      {
        "containerPort": 8060,
        "hostPort": 0,
        "labels": {},
        "name": "grpc",
        "protocol": "tcp",
        "servicePort": 10104
      }
    ]
  },
  "networks": [
    {
      "mode": "container/bridge"
    }
  ]
}
```
## 验证7层 mTLS
citadel 可以使服务之间通过7层的TLS加密通信。
1. 为了验证，我们可以先部署两个服务`httpbin` 和 `sleep`：
```
kubectl apply -f https://github.com/harryge00/mylinuxrc/blob/master/dcos/istio/security/httpbin.json 
kubectl apply -f https://github.com/harryge00/mylinuxrc/blob/master/dcos/istio/security/sleep.json
```
通过 nsenter 进入 sleep的namespace：
```
root@b729422b-0a96-4479-a843-27243ed5d5df:/# curl httpbin.marathon.slave.mesos:8000/ip
{
  "origin": "127.0.0.1"
}
```
2. 启动全局mtls规则：
```
cat <<EOF | kubectl apply -f -
apiVersion: "authentication.istio.io/v1alpha1"
kind: "MeshPolicy"
metadata:
  name: "default"
spec:
  peers:
  - mtls: {}
EOF

meshpolicy "default" created
```

再次 nsenter 进入 sleep的namespace：
```
root@b729422b-0a96-4479-a843-27243ed5d5df:/# curl httpbin.marathon.slave.mesos:8000/ip
upstream connect error or disconnect/reset before headers
```
此时，由于服务间必须要用tls通信，而目前没有指定envoy启用mtls，所以报错

3. 使 envoy 使用mtls
```
cat <<EOF | kubectl apply -f -
apiVersion: "networking.istio.io/v1alpha3"
kind: "DestinationRule"
metadata:
  name: "default"
  namespace: "default"
spec:
  host: "*.marathon.slave.mesos"
  trafficPolicy:
    tls:
      mode: ISTIO_MUTUAL
EOF

destinationrule "default" created
```
此时，再次nsenter 进入sleep，就可以通过mtls 来访问 httpbin:
```
root@b729422b-0a96-4479-a843-27243ed5d5df:/# curl  httpbin.marathon.slave.mesos:8000/ip
{
  "origin": "127.0.0.1"
}
```