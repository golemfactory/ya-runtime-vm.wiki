
```js
{ deploy: {
   net: [{ id: "id", ip: "10.0.0.2", mask: "255.255.0.0" }],
   hosts: { master: "10.0.0.1" },
   nodes: { "10.0.0.1": "0xdeadbeef" },
   progress : { updateInterval: "300ms" },
   volumes: {
      "/": { storage: { size: "10g", errors: "panic" } } 
   }
}
```

# Volumes

can be in 2 forms. array of string is list that overides image defined volumes.
eg.

It is mapping keys are mount points and values are volume definitions.

for example:

```js
{ 
  deploy: {
    volumes: {
        "/golem/input": { host: {} }, 
        "/golem/output": { host: {} }
        "/": { ram: { size: "1g" }
    }
  }
}
```

Alternatively, a simplified form can be supplied:

```js
{ 
  deploy: {
    volumes: ["/golem/input", "/golem/output"]
  }
}
```

Whereas `volumes: ["/foo", "/bar"]` desugars into `volumes: { "/foo": { host: {} }, "/bar": { host: {} } }`

Definition for rootfs.

## Variants:

### ram

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **size** | **String** |  | [required] |

### storage

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **size** | **String** | size formatting below | [required] |
| **preallocate** | **String** | size formatting below | [optional] [default to 0] |
| **errors** | **String** | possible values `continue`, `remount-ro`, `panic` | [optional] [default to `continue`] |

#### Size formatting

Size is formatted as a floating-point number suffixed by the unit, supporting both SI units (powers of 10) and binary units (powers of 2). The units are not case-sensitive and whitespace is permitted between the number and the unit.

Powers of 10
| Long | Short | Value |
| ---- | ----- | ----- |
| b | [n/a] | 10^0 |
| kb | k | 10^3 |
| mb | m | 10^6 |
| gb | g | 10^9 |
| tb | t | 10^12 |
| pb | p | 10^15 |

Powers of 2
| Long | Short | Value |
| ---- | ----- | ----- |
| b | [n/a] | 2^0 |
| kib | ki | 2^10 |
| mib | mi | 2^20 |
| gib | gi | 2^30 |
| tib | ti | 2^40 |
| pib | pi | 2^50 |

### host

This is used for creating a mount point for transfering files between requestor and provider. This variant is not permitted for the root directory.

## Examples

1. Root file system that can grow upto 1 gigabyte. no preallocation. container will panic if error occurs.

```js
{ 
  deploy: {
    volumes: {
        "/": { storage: { size: "1g",  errors: "panic" }
    }
  }
}
```

2. Root fs, with prealoocated 10GB storage.

```js
{ 
  deploy: {
    volumes: {
        "/": { storage: { size: "10g",  preallocate: "10g" }
    }
  }
}
```

3. Root fs with in memory overflow size 1g

```js
{ 
  deploy: {
    volumes: {
        "/": { tmpfs: { size: "1g" }
    }
  }
}
```

4. Disable image volume definition for  `/golem/input`

```js
{ 
  deploy: {
    volumes: {
        "/golem/input": null
    }
  }
}
```

