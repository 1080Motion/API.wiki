# Data Samples (Web API)

> *Note:* this page does *not* apply to the grpc API. gRPC uses protobuf for serialization

When the raw data samples are returned by the web api they provided as a [base64](https://en.wikipedia.org/wiki/Base64) encoded string of binary data.
This is done to save bandwidth since the same data in real JSON format would be _enormous_.

The binary data represent the samples packed into a byte array:

* Each sample consists of five 32bit floating point values in the following order:
  1) TimeSinceStart
  2) Position
  3) Speed
  4) Acceleration
  5) Force
* This means that each sample is occupying `5 * 4 = 20 bytes`
* Total number of samples is therefore `byte array length / 20`

See [Data Structure/Samples](https://github.com/1080Motion/API/wiki/Data-structure#data-samples) for more details about the individual values.

## Examples
### .NET/C#
In C#, it's easiest to use the [BinaryReader](https://learn.microsoft.com/en-us/dotnet/api/system.io.binaryreader) to extract the data
```csharp
private const int BytesPerSample = 5 * sizeof(float);

private static PublicDataSample DeserializeSingleSample(BinaryReader reader)
{
    var sample = new PublicDataSample
    {
        TimeSinceStart = reader.ReadSingle(),
        Position = reader.ReadSingle(),
        Speed = reader.ReadSingle(),
        Acceleration = reader.ReadSingle(),
        Force = reader.ReadSingle(),
    };
    return sample;
}

/// <summary>
/// Takes a byte array returned 
/// original list of samples. 
/// </summary>
/// <param name="bytes">Byte array holding the serialized list of samples</param>
public static PublicDataSample[]? DeserializeList(string? base64data)
{
    if (base64data == null)
        return null;
    byte[] bytes = Convert.FromBase64String(base64data);
    if (bytes.Length == 0)
        return Array.Empty<PublicDataSample>();
    if (bytes.Length % BytesPerSample != 0)
        throw new Exception("Incorrect length of byte[]");

    int numSamples = bytes.Length / BytesPerSample;
    using var reader = new BinaryReader(new MemoryStream(bytes));
    return DeserializeList(reader, numSamples);
}

private static PublicDataSample[] DeserializeList(BinaryReader reader, int numSamples)
{
    var samples = new PublicDataSample[numSamples];
    for (int i = 0; i < samples.Length; i++)
    {
        samples[i] = DeserializeSingleSample(reader);
    }

    return samples;
}
```

### Python
This example uses `base64.b64decode` to convert the string to a byte array and then `struct.unpack` to extract the individual values
```python
# Decode sample data
# :param sample_data: sampledata is base64 encoded. Each sample consists of 5 floating point values (32bit); i.e., * 4 = 20 bytes. Note: the total number of samples is therefore "byte array length / 20"
def _decode_sample_data(self, sample_data):        
    sample_data = base64.b64decode(sample_data)
    n_samples = int(len(sample_data)/20) # 20: 5 floats [TimeSinceStart, Position, Speed, Acceleration, Force] -> 5 x 4 (float = 32bits = 4 bytes)
    time_since_start = []
    position = []
    speed = []
    acceleration = []
    force = []

    for i in range(n_samples):
        time_since_start.append(struct.unpack("<f", sample_data[i*20:i*20+4])[0])
        position.append(struct.unpack("<f", sample_data[i*20+4:i*20+8])[0])
        speed.append(struct.unpack("<f", sample_data[i*20+8:i*20+12])[0])
        acceleration.append(struct.unpack("<f", sample_data[i*20+12:i*20+16])[0])
        force.append(struct.unpack("<f", sample_data[i*20+16:i*20+20])[0])
  
    return time_since_start, position, speed, acceleration, force
```

## Other languages

If you have access the API using another language than above, consider sharing your code with 1080 motion so it can be put here to benefit other users. Just add an [issue here on github](https://github.com/1080Motion/API/issues) with your code.