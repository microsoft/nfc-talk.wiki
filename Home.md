# Introduction

NFC Talk application is a simple demonstration of connection initiation by either tapping devices together or by searching for nearby devices, using the Windows Phone 8 Proximity API, the `Windows.Networking.Proximity.PeerFinder` and the related classes.

![Screenshot 1](https://raw.github.com/nokia-developer/nfc-talk/master/doc/nfc_talk_ss_tap_small.png)&nbsp;
![Screenshot 2](https://raw.github.com/nokia-developer/nfc-talk/master/doc/nfc_talk_ss_settings_small.png)&nbsp;
![Screenshot 3](https://raw.github.com/nokia-developer/nfc-talk/master/doc/nfc_talk_ss_chat_small.png)

The application contains a settings page, a connect (main) page, searched peers page, and a chatting page. Two devices can be connected by tapping them together or by searching for nearby devices. After a connection has been set up, both devices move to the chatting page and messages can be sent between the devices. Notice that after the connection has been initiated, the devices can be taken away from each other also in the tab based scenario, so there is no need to hold the devices close to each other while chatting.

# Implementation

## Architecture

![Architecture](https://raw.github.com/nokia-developer/nfc-talk/master/doc/architecture.png)

### User interface

Application UI consists of five `ApplicationPage` derived pages:

* `MainPage` which acts as the point of starting a chat session by bringing devices close to each other.
* `SettingsPage` which is used to configure the user's chat name.
* `TalkPage` which is displayed while a chat session is active and connection between devices is up.
* `PeersPage` which is displayed after a successful search for nearby Bluetooth peers.
* `AboutPage` which contains some information about the application.

### Data context

`DataContext` is used as a singleton object. Its purpose is to own data that is accessed from multiple pages and is thus in the context of the whole application. The data in question is the instance of `Communication`, instance of `Settings`, and all sent and received `Message`s. `DataContext` also has saving and loading methods for supporting application tombstoning while still retaining the configured user chat name and messages from previous chat sessions.

### Communication

Communication between devices is built on the Windows Phone 8 Proximity API, especially the `PeerFinder` that provides a very simple way to detect other devices as they come near to a device and also to open a `StreamSocket` connection to the other device. The socket is opened over Bluetooth or WLAN, and almost all of this is invisible to the Proximity API user.

#### Protocol

Byte order is little endian for all communication, and text encoding is UTF-8. Protocol version is transmitted in every message.

| Message | Version (0.0.0.4-) | Identifier | Length | Content |
| ------- | ------------------ | ---------- | ------ | ------- |
| Send chat name | `UInt32` 0 | `UInt32` 0 | `Uint32` Name length in bytes | `string` Name |
| Send message | `UInt32` 0 | `UInt32` 1 | `Uint32` Text length in bytes | `string` Text |

Chat name must be sent before any chat messages. If a message of an unrecognised protocol version is encountered, the connection shall be terminated.

## Connecting and transmitting data

Please notice that the code here is for explanatory purposes only, and is not complete or exactly as in the NFC Talk source.

Initiating connection starts with calling `static void PeerFinder.Start()`:

```c#
using Windows.Networking.Proximity; // PeerFinder
using Windows.Networking.Sockets; // StreamSocket
using Windows.Storage.Streams; // DataWriter, DataReader

...

/// <summary>
/// Peer to peer communication abstraction. Handles creating socket connections
/// from tap events and also further handles sending and receiving chat messages.
/// </summary>
class Communication : INotifyPropertyChanged
{
    ...

    /// <summary>
    /// Chat name of the other device.
    /// </summary>
    public string PeerName
    {
        ...
    }

    /// <summary>
    /// Searched peers for the last completed search operation.
    /// </summary>
    public IReadOnlyList<PeerInformation> Peers
    {
        ...
    }

    private enum ConnectionStatusValue
    {
        Idle = 0,
        Searching,

        ...

        Connected
    };

    private ConnectionStatusValue _status;
    private StreamSocket _socket;
    private DataWriter _writer;
    private DataReader _reader;

    /// <summary>
    /// Start listening to tap events and attempt to connect if such occurs.
    /// </summary>
    public void Start()
    {
        if (_status == ConnectionStatusValue.Idle)
        {
            _status = ConnectionStatusValue.Searching;

            ...

            PeerFinder.TriggeredConnectionStateChanged += TriggeredConnectionStateChanged;
            PeerFinder.ConnectionRequested += ConnectionRequested;

            PeerFinder.Start();
        }
        else
        {
            ...
        }
    }

    ...
}
```

When another device has been found and socket connection is set up, `DataReader` and `DataWriter` are created and listening to incoming messages is started:

```c#
...

class Communication : INotifyPropertyChanged
{
    ...

    /// <summary>
    /// Event handler to be executed when PeerFinder's TriggeredConnectionStateChanged fires.
    /// </summary>
    private void TriggeredConnectionStateChanged(object sender, TriggeredConnectionStateChangedEventArgs e)
    {
        switch (e.State)
        {
            ...

            case TriggeredConnectState.Completed:
                {
                    PeerFinder.TriggeredConnectionStateChanged -= TriggeredConnectionStateChanged;
                    PeerFinder.ConnectionRequested -= ConnectionRequested;

                    _socket = e.Socket; // acquire socket from event arguments

                    // initialize DataWriter used to write to the socket
                    _writer = new DataWriter(e.Socket.OutputStream);
                    _writer.ByteOrder = Windows.Storage.Streams.ByteOrder.LittleEndian;
                    _writer.UnicodeEncoding = Windows.Storage.Streams.UnicodeEncoding.Utf8;

                    // initialize DataReader used to read from the socket
                    _reader = new DataReader(e.Socket.InputStream);
                    _reader.ByteOrder = Windows.Storage.Streams.ByteOrder.LittleEndian;
                    _reader.UnicodeEncoding = Windows.Storage.Streams.UnicodeEncoding.Utf8;

                    _status = ConnectionStatusValue.Connected;

                    ListenAsync();

                    SendNameAsync(NFCTalk.DataContext.Singleton.Settings.Name);

                    ...
                 }
                 break;

             ...
        }

        ...
    }

    ...
}
```

```c#
...

class Communication : INotifyPropertyChanged
{
    ...

    /// <summary>
    /// Listens to incoming transmissions.
    /// </summary>
    private async Task ListenAsync()
    {
        try
        {
            while (true)
            {
                await GuaranteedLoadAsync(sizeof(UInt32));
                uint version = _reader.ReadUInt32();

                if (version == 0)
                {
                    await GuaranteedLoadAsync(sizeof(UInt32));
                    uint code = _reader.ReadUInt32();

                    switch (code)
                    {
                        case 0: // name
                            {
                                await GuaranteedLoadAsync(sizeof(UInt32));
                                uint length = _reader.ReadUInt32();

                                await GuaranteedLoadAsync(length);
                                string name = _reader.ReadString(length);

                                PeerName = name;
                            }
                            break;

                        case 1: // message
                            {
                                await GuaranteedLoadAsync(sizeof(UInt32));
                                uint length = _reader.ReadUInt32();

                                await GuaranteedLoadAsync(length);
                                string text = _reader.ReadString(length);

                                Message m = new Message()
                                    {
                                        Name = PeerName,
                                        Text = text,
                                        Direction = Message.DirectionValue.In
                                    };

                                ...
                            }
                            break;
                    }
                }
                else
                {
                    throw new Exception("Protocol version mismatch");
                }
            }
        }
        catch (Exception)
        {
            ...
        }

    /// <summary>
    /// Attempts to load the requested amount of bytes. Throws an Exception
    /// if the connection is no longer up.
    /// </summary>
    /// <param name="length">Amount of incoming bytes to load</param>
    private async Task GuaranteedLoadAsync(uint length)
    {
        DataReaderLoadOperation op;

        while (length != _reader.UnconsumedBufferLength)
        {
            op = _reader.LoadAsync(length - _reader.UnconsumedBufferLength);

            if (await op.AsTask<uint>() == 0)
            {
                throw new Exception();
            }
        }
    }

    ...
}
```

Sending name and messages is simple using the `DataWriter` instantiated earlier:

```c#
...

class Communication : INotifyPropertyChanged
{
    ...

    /// <summary>
    /// Sends chat name to the other device.
    /// </summary>
    /// <param name="name">Chat name to send</param>
    private async Task SendNameAsync(string name)
    {
        try
        {
            _writer.WriteUInt32(0); // protocol version
            _writer.WriteUInt32(0); // operation identifier

            uint length = _writer.MeasureString(name);
            _writer.WriteUInt32(length);
            _writer.WriteString(name);

            await _writer.StoreAsync();
        }
        catch (Exception)
        {
            ...
        }
    }

    /// <summary>
    /// Sends a chat message to the other device.
    /// </summary>
    /// <param name="m">Message to send</param>
    public async Task SendMessageAsync(Message m)
    {
        try
        {
            if (m.Text.Length > 0)
            {
                _writer.WriteUInt32(0); // protocol version
                _writer.WriteUInt32(1); // operation identifier

                uint length = _writer.MeasureString(m.Text);
                _writer.WriteUInt32(length);
                _writer.WriteString(m.Text);

                await _writer.StoreAsync();
            }
        }
        catch (Exception)
        {
            ...
        }
    }

    ...
}
```

Connections can be established also by initiating a search for nearby devices over Bluetooth, and connecting to a found peer. Connecting to the peer invokes the `ConnectionRequested` event in the other device.

```c#
...

class Communication : INotifyPropertyChanged
{
    ...

    /// <summary>
    /// Search for nearby devices running NFC Talk. Uses Bluetooth.
    /// </summary>
    public async void Search()
    {
        if (_status != ConnectionStatusValue.Idle)
        {
            ...

            try
            {
                ...

                Peers = await PeerFinder.FindAllPeersAsync();

                ...
            }
            catch (Exception)
            {
                ...
            }
        }
        else
        {
            ...
        }
    }

    /// <summary>
    /// Connect to detected remote device.
    /// <param name="peer">Peer to connect to</param>
    /// </summary>
    public async void Connect(PeerInformation peer)
    {
        ...

        try
        {
            ...

            _socket = await PeerFinder.ConnectAsync(peer);

            if (_socket != null)
            {
                PeerFinder.TriggeredConnectionStateChanged -= TriggeredConnectionStateChanged;
                PeerFinder.ConnectionRequested -= ConnectionRequested;

                _status = ConnectionStatusValue.Connected;

                _writer = new DataWriter(_socket.OutputStream);
                _writer.UnicodeEncoding = Windows.Storage.Streams.UnicodeEncoding.Utf8;
                _writer.ByteOrder = Windows.Storage.Streams.ByteOrder.LittleEndian;

                _reader = new DataReader(_socket.InputStream);
                _reader.UnicodeEncoding = Windows.Storage.Streams.UnicodeEncoding.Utf8;
                _reader.ByteOrder = Windows.Storage.Streams.ByteOrder.LittleEndian;

                ListenAsync();

                SendNameAsync(NFCTalk.DataContext.Singleton.Settings.Name);

                ...
            }

            ...
        }
        catch (Exception)
        {
            ...
        }
    }

    /// <summary>
    /// Event handler to be executed when PeerFinder's ConnectionRequested fires.
    /// </summary>
    private async void ConnectionRequested(object sender, ConnectionRequestedEventArgs e)
    {
        try
        {
            ...

            _socket = await PeerFinder.ConnectAsync(e.PeerInformation);

            PeerFinder.TriggeredConnectionStateChanged -= TriggeredConnectionStateChanged;
            PeerFinder.ConnectionRequested -= ConnectionRequested;

            _writer = new DataWriter(_socket.OutputStream);
            _writer.UnicodeEncoding = Windows.Storage.Streams.UnicodeEncoding.Utf8;
            _writer.ByteOrder = Windows.Storage.Streams.ByteOrder.LittleEndian;

            _reader = new DataReader(_socket.InputStream);
            _reader.UnicodeEncoding = Windows.Storage.Streams.UnicodeEncoding.Utf8;
            _reader.ByteOrder = Windows.Storage.Streams.ByteOrder.LittleEndian;

            _status = ConnectionStatusValue.Connected;

            ListenAsync();

            SendNameAsync(NFCTalk.DataContext.Singleton.Settings.Name);

            ...
        }
        catch (Exception)
        {
            ...
        }
    }

    ...
}
```

Established connection can be disconnected by calling `void Disconnect()`, and finally the whole proximity functionality can be stopped by calling `void Stop()`:

```c#
...

class Communication : INotifyPropertyChanged
{
    ...

    /// <summary>
    /// Disconnect currently active connections and continue listening for new connections.
    /// </summary>
    public void Disconnect()
    {
        if (_status == ConnectionStatusValue.Connected)
        {
            if (_socket != null)
            {
                _socket.Dispose();
                _socket = null;
            }

            PeerFinder.TriggeredConnectionStateChanged += TriggeredConnectionStateChanged;
            PeerFinder.ConnectionRequested += ConnectionRequested;

            _status = ConnectionStatusValue.Searching;
        }
    }

    /// <summary>
    /// Disconnect currently active connections and/or stop listening to tap events.
    /// </summary>
    public void Stop()
    {
        PeerFinder.Stop();

        switch (_status)
        {
            ...

            case ConnectionStatusValue.Searching:
                {
                    PeerFinder.TriggeredConnectionStateChanged -= TriggeredConnectionStateChanged;
                    PeerFinder.ConnectionRequested -= ConnectionRequested;
                }
                break;

            case ConnectionStatusValue.Connected:
                {
                    if (_socket != null)
                    {
                        _socket.Dispose();
                        _socket = null;
                    }
                }
                break;
        }

        _status = ConnectionStatusValue.Idle;
    }

    ...
}
```
