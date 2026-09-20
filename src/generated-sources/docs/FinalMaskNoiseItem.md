# FinalMaskNoiseItem

Packet camouflage item used by FinalMask. Unlike Freedom noise, this has no apply_to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** |  | [optional] [default to undefined]
**packet** | [**Packet**](Packet.md) |  | [optional] [default to undefined]
**delay** | [**Delay**](Delay.md) |  | [optional] [default to undefined]
**rand** | [**Rand**](Rand.md) |  | [optional] [default to undefined]
**randRange** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { FinalMaskNoiseItem } from './api';

const instance: FinalMaskNoiseItem = {
    type,
    packet,
    delay,
    rand,
    randRange,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
