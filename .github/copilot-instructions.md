# Consul AI Coding Agent Instructions

## Project Overview

Consul is a distributed service mesh, service discovery, and configuration system written in Go. It consists of server agents (with Raft consensus), client agents, and multiple subsystems including ACL, RPC (both net/rpc and gRPC), state storage, and a controller-based resource architecture.

**Key architectural components:**
- `agent/`: Client and HTTP API layer
- `agent/consul/`: Server-side logic, Raft, state management
- `internal/controller/`: New resource-oriented controller runtime (v2 architecture)
- `proto/` and `proto-public/`: Internal and public gRPC definitions
- `agent/structs/`: RPC request/response types and core data structures
- `acl/`: Authorization subsystem with policy evaluation
- `website/content/`: Official documentation (commands, API reference, troubleshooting)

## Build & Development Workflow

### Essential Commands
```bash
# Build for local dev (creates ./bin/consul and installs to $GOPATH/bin)
make dev

# Run all tests across all modules (sdk, api, root)
make test

# Run tests for a specific package
go test -tags '$(GOTAGS)' ./agent/consul/...

# Lint all modules
make lint

# Regenerate protobuf definitions and mocks
make proto
```

### Testing Patterns
- Use `testrpc.WaitForLeader(t, a.RPC, "dc1")` to wait for cluster readiness
- Use `testutil.TempDir(t, "prefix")` for temporary directories
- Tests requiring a full agent: `agent.TestAgent` or `agent.StartTestAgent`
- Agent tests often run with `t.Parallel()` and require proper cleanup

### Protobuf Workflow
- Private/internal protobufs: `proto/` directory
- Public protobufs (external consumption): `proto-public/` directory  
- After modifying `.proto` files, run `make proto-gen` to regenerate Go code
- Protobuf package naming must follow `hashicorp.consul.internal.*` pattern

## Code Organization & Patterns

### Community vs Enterprise Split
Files ending in `_ce.go` are Community Edition-only; build tag: `//go:build !consulent`
- Enterprise files use `//go:build consulent` and are not in this repo
- Common pattern: `_ce.go` files provide stubs/minimal implementations
- Example: `acl/acl_ce.go` defines `DefaultPartitionName = ""`

### Import Grouping
Use three-section import style (enforced by `goimports -local github.com/hashicorp/consul/`):
```go
import (
    // 1. Standard library
    "context"
    "fmt"

    // 2. External dependencies
    "github.com/hashicorp/go-hclog"

    // 3. Consul internal packages
    "github.com/hashicorp/consul/agent/structs"
    "github.com/hashicorp/consul/acl"
)
```

### RPC System Architecture
Two parallel RPC systems coexist:
- **Legacy**: `net/rpc` over multiplexed server port (8300) - majority of endpoints
- **Modern**: gRPC over same multiplexed port or dedicated external port (8502)
- Server port multiplexing: First byte indicates protocol (Raft/RPC/gRPC/TLS ALPN)
- See `agent/consul/rpc.go` `handleConn` for routing logic

### State Store (MemDB)
- In-memory database using `hashicorp/go-memdb` with tables and indexes
- Schema defined in `agent/consul/state/schema.go`
- Two indexer styles: generic reflect-based (`StringFieldIndex`) and custom function-based
- Raft persistence through FSM in `agent/consul/fsm/`

### V2 Resource-Oriented Architecture
New controller pattern introduced in Consul 1.16:
- Generic resource CRUD via `proto-public/pbresource/resource.proto`
- Controllers implement business logic as reconciliation loops
- Register resource types in type registry with validation/auth hooks
- Controllers live in `internal/controller/` and feature-specific packages
- See `docs/v2-architecture/controller-architecture/` for details

### ACL System
- Token-based authorization with policies, roles, and identities
- Tokens resolve to `Authorizer` interface for enforcement decisions
- Files: `acl/policy_authorizer.go` for policy evaluation
- `agent/structs/` defines ACL entities (Token, Policy, Role)

## Common Tasks

### Adding a New Config Field
See checklist: `docs/config/checklist-adding-config-fields.md`

### Adding a New RPC Endpoint
1. Define request/response structs in `agent/structs/`
2. Add deep-copy generation if needed (see `structs.deepcopy.go`)
3. Implement endpoint in `agent/consul/<subsystem>.go`
4. Add HTTP handler in `agent/<feature>_endpoint.go`
5. Update state store operations if persisting data

### Working with Controllers
1. Define resource type in `proto-public/` or `internal/`
2. Register type in type registry with validation
3. Create controller using `controller.NewController()`
4. Implement `Reconciler` interface
5. Add watches for dependencies using `WithWatch()`

## Testing Requirements

- All exported functions should have tests
- Integration tests go in `test-integ/` or `test/integration/`
- Use `require` from testify for assertions (preferred over `assert`)
- For changelog-worthy changes, add entry with `make changelog` or manually in `.changelog/`

## Documentation

Detailed developer docs are in `docs/`:
- `docs/rpc/` - RPC architecture and multiplexing  
- `docs/acl/` - ACL entity relationships
- `docs/persistence/` - Raft and state store
- `docs/v2-architecture/controller-architecture/` - Controller patterns

User-facing docs are in `website/` and deployed to developer.hashicorp.com.

## Creating Operational & Troubleshooting Scripts

When creating scripts to help run and troubleshoot Consul, leverage the `website/content/` documentation:

### Key Documentation Resources
- **Commands**: `website/content/commands/` - All CLI commands with options and examples
- **HTTP API**: `website/content/api-docs/` - Complete REST API reference
- **Troubleshooting**: `website/content/docs/troubleshoot/` - Common issues and solutions

### Essential Commands for Scripts

**Health & Status Monitoring:**
```bash
# Check cluster membership and node status
consul members [-detailed] [-wan] [-status=<filter>]

# View agent information (raft status, serf info, etc.)
consul info

# Stream logs at various levels (trace, debug, info, warn, error)
consul monitor [-log-level=<level>] [-log-json]

# Comprehensive debug bundle for support cases
consul debug [-duration=5m] [-interval=30s] [-capture=<target>]
```

**Key HTTP API Endpoints for Automation:**
- `/v1/status/leader` - Get Raft leader
- `/v1/status/peers` - List all Raft peers
- `/v1/agent/host` - Host resource information (CPU, memory, disk)
- `/v1/agent/members` - Cluster membership info
- `/v1/health/node/:node` - All checks for a node
- `/v1/health/checks/:service` - All checks for a service
- `/v1/health/service/:service` - Healthy instances of a service

**Troubleshooting Helpers:**
```bash
# Check port connectivity (8300, 8301, 8302, 8500, 8501, 8502, 8503, 8600)
consul troubleshoot ports [-host=<host>] [-ports=<custom-ports>]

# Upstream connectivity issues
consul troubleshoot upstreams

# Proxy configuration issues
consul troubleshoot proxy
```

### Script Development Patterns

1. **Always check cluster health first**: Use `consul info` to verify raft state (leader/follower), applied_index, and peer count
2. **Parse JSON when possible**: Most commands support `-format=json` or use HTTP API with `curl/jq`
3. **Handle ACL tokens**: Commands accept `-token` flag; HTTP API uses `X-Consul-Token` header
4. **Consider multi-DC**: Use `-datacenter` flag or `?dc=<name>` query param
5. **Enterprise features**: Check for `-namespace` and `-partition` flags in commands
6. **Filtering**: Many endpoints support `-filter` expressions (see `/catalog/nodes` API docs for syntax)

### Common Script Use Cases

**Health Check Script Example Pattern:**
```bash
# 1. Verify leader exists
consul operator raft list-peers

# 2. Check all nodes are alive
consul members -status=alive

# 3. Query service health
curl http://localhost:8500/v1/health/service/my-service?passing=true

# 4. Check specific node's checks
curl http://localhost:8500/v1/health/node/my-node
```

**Debug Collection Script Pattern:**
```bash
# Use consul debug with specific captures to avoid sensitive data
consul debug \
  -duration=2m \
  -interval=10s \
  -capture=agent \
  -capture=host \
  -capture=members \
  -capture=metrics \
  -output=/tmp/consul-debug
```

### Website Documentation Structure
- `website/content/commands/*.mdx` - CLI command reference with usage, options, examples
- `website/content/api-docs/*.mdx` - HTTP API endpoints with request/response schemas
- `website/content/docs/troubleshoot/*.mdx` - Troubleshooting guides and FAQs
- `website/content/docs/reference/` - Configuration references and architecture details

**When writing scripts**: Always reference the corresponding command or API documentation in comments for maintainability.

## Testing Environment: Shikari VMs

Use the **"shikari"** local VM environment for testing commands and scripts before production use.

### Available Test Cluster
Currently available cluster: **"leader"** with the following nodes:
- `leader-cli-01` (192.168.105.148) - Client agent
- `leader-srv-01` (192.168.105.150) - Server agent
- `leader-srv-02` (192.168.105.149) - Server agent
- `leader-srv-03` (192.168.105.151) - Server agent

**Note**: Cluster names, VM names, IP addresses, and status may change depending on the use case. Always verify current cluster state before testing.

### Checking Available VMs
```bash
# List all pingable IPs in the test environment
/Users/mikael/2-git/repro/shikari-scenarios/scripts/list-pingable-ips.sh

# Alternative commands to check cluster status
limactl list      # List all Lima VMs
shikari list      # List shikari-managed clusters

# Example output:
# CLUSTER    VM NAME           IP(lima1-shared)   STATUS
# -------    -------           -----------------  ------
# leader     leader-cli-01     192.168.105.148    Running
# leader     leader-srv-01     192.168.105.150    Running
# leader     leader-srv-02     192.168.105.149    Running
# leader     leader-srv-03     192.168.105.151    Running
```

### Testing Scripts Against Shikari
When developing or testing scripts:

1. **Test API calls** against the available IPs:
   ```bash
   # Check cluster leader
   curl http://192.168.105.150:8500/v1/status/leader
   
   # List cluster members
   curl http://192.168.105.150:8500/v1/agent/members
   
   # Query service health
   curl http://192.168.105.150:8500/v1/health/service/consul
   ```

2. **Test CLI commands** remotely (if SSH access available):
   ```bash
   # Run consul commands on a specific node
   ssh user@192.168.105.150 "consul members"
   ssh user@192.168.105.150 "consul info"
   ssh user@192.168.105.150 "consul operator raft list-peers"
   ```

3. **Test monitoring scripts** that check multiple nodes:
   ```bash
   # Iterate through all server nodes
   for ip in 192.168.105.150 192.168.105.149 192.168.105.151; do
     echo "Checking $ip..."
     curl -s http://$ip:8500/v1/status/leader
   done
   ```

### Best Practices for Shikari Testing
- Always test scripts in shikari before running in production
- Use shikari to validate API responses and error handling
- Test multi-node scenarios (leader election, failures) safely
- Verify script output formatting and parsing logic
- Check ACL token handling if ACLs are enabled in test cluster

**Note**: Shikari provides a safe sandbox for destructive operations like leadership transfers, node failures, and configuration changes.

## Verifying Consul Behavior Through Code

When documentation is unclear or you need to understand exact behavior, examine the Go source code:

### Finding Command Implementations
CLI commands are in `command/` directory with clear naming:
```
command/debug/        -> consul debug
command/members/      -> consul members
command/monitor/      -> consul monitor
command/info/         -> consul info
command/troubleshoot/ -> consul troubleshoot subcommands
```

Each command directory contains:
- `<command>.go` - Main command logic and flag parsing
- `<command>_test.go` - Tests showing usage patterns

**Example**: To understand `consul debug` captures, check `command/debug/debug.go` for capture targets.

### HTTP API to Handler Mapping
HTTP endpoints map to handlers in `agent/`:
```
/v1/status/*     -> agent/consul/state_store.go, agent/consul/leader.go
/v1/health/*     -> agent/health_endpoint.go
/v1/agent/*      -> agent/agent_endpoint.go
/v1/catalog/*    -> agent/catalog_endpoint.go
```

**Pattern**: Find `agent/<feature>_endpoint.go` for HTTP handlers, which call into `agent/consul/` for server operations.

**Example**: 
```go
// agent/health_endpoint.go
func (s *HTTPHandlers) HealthServiceNodes(resp http.ResponseWriter, req *http.Request) (interface{}, error)
  -> calls agent.RPC("Health.ServiceNodes", ...)
    -> agent/consul/health_endpoint.go: func (h *Health) ServiceNodes(...)
```

### Understanding State Store Operations
For data retrieval/storage patterns, check `agent/consul/state/`:
- `state_store.go` - Main state store with CRUD operations
- `<entity>.go` - Specific entity operations (e.g., `catalog.go`, `checks.go`)
- `schema.go` - MemDB table definitions and indexes

**Example**: To see how service queries work, check `state_store.go` methods like `ServiceNodes()`.

### RPC Request/Response Structures
All RPC types are in `agent/structs/`:
```go
// agent/structs/structs.go
type ServiceSpecificRequest struct {
    Datacenter      string
    ServiceName     string
    QueryOptions    // includes Token, Namespace, Partition
}
```

These structs show exactly what fields are available for filtering, querying, and ACL requirements.

### Key Code Patterns to Recognize

**1. ACL Enforcement Pattern:**
```go
// Most handlers check ACLs before operations
authz, err := s.agent.delegate.ResolveToken(token)
if err := authz.NodeRead(node, nil); err != nil {
    return acl.ErrPermissionDenied
}
```

**2. Multi-DC Forwarding:**
```go
// RPC calls may forward to remote DC
if dc != s.agent.config.Datacenter {
    return s.agent.forwardDC("Health.ServiceNodes", dc, args, reply)
}
```

**3. Blocking Query Pattern:**
```go
// Many queries support blocking for real-time updates
return s.blockingQuery(&args.QueryOptions, &reply.QueryMeta,
    func(ws memdb.WatchSet, state *state.Store) error {
        // Query implementation
    })
```

### Common Investigation Workflows

**To understand a CLI command:**
1. Find command in `command/<name>/`
2. Look at flag definitions and Run() method
3. Trace HTTP or RPC calls made
4. Check corresponding API docs in `website/content/`

**To understand an HTTP endpoint:**
1. Find handler in `agent/<feature>_endpoint.go`
2. Look for RPC call signature (e.g., `s.agent.RPC("Health.ServiceNodes", ...)`)
3. Find RPC implementation in `agent/consul/<feature>_endpoint.go`
4. Check state store query in `agent/consul/state/`

**To understand data structures:**
1. Check `agent/structs/structs.go` for RPC types
2. Look at JSON tags for HTTP API field names
3. Check `DeepCopy()` methods for nested structure cloning
4. Review validation logic in the struct's package

**To trace a feature end-to-end:**
```
CLI command (command/) 
  -> HTTP request to agent (agent/*_endpoint.go)
    -> RPC to server (agent/consul/*_endpoint.go)
      -> State store query (agent/consul/state/)
        -> Data structures (agent/structs/)
```

### Useful Code Search Patterns

- Find all ACL checks: `grep -r "authz\." agent/`
- Find RPC endpoints: `grep -r "func.*RPC" agent/consul/`
- Find HTTP handlers: `grep -r "func.*HTTP" agent/`
- Find state store queries: `grep -r "func.*state.Store" agent/consul/state/`
- Find command implementations: `ls command/*/` 

**When code contradicts documentation**: The code is the source of truth. Document any discrepancies found.
