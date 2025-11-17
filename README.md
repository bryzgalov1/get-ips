# Получение IP-адреса используя WebRTC

<p>
    Принцип основан на процессе <b>Interactive Connectivity Establishment (ICE)</b>, который <b>WebRTC</b>
    использует для
    установления одноранговых соединений (P2P). В рамках этого процесса браузер генерирует так называемые
    "ICE-кандидаты", содержащие сетевую информацию, включая IP-адреса, и обменивается ею с STUN-сервером, чтобы
    узнать свой внешний IP. JavaScript на странице может перехватить этих кандидатов и извлечь IP-адреса.
</p>

<p><strong>Для определения публичного IP-адреса требуется обращение к STUN-серверу.</strong></p>

`Demo` [https://bryzgalov1.github.io/get-ips](https://bryzgalov1.github.io/get-ips)

```js
const getIPs = (() => {
    let pc = null;

    return (callback) => {
        if (pc) {
            pc.close();
        }
        const RTCPeerConnection = window.RTCPeerConnection || window.mozRTCPeerConnection || window.webkitRTCPeerConnection;

        if (!RTCPeerConnection) {
            throw new Error("WebRTC не поддерживается в этом браузере.");
        }

        pc = new RTCPeerConnection({
            iceServers: [
                // Google
                { urls: 'stun:stun.l.google.com:19302' },
                { urls: 'stun:stun1.l.google.com:19302' },
                { urls: 'stun:stun2.l.google.com:19302' },
                { urls: 'stun:stun3.l.google.com:19302' },
                { urls: 'stun:stun4.l.google.com:19302' },
                // Cloudflare
                { urls: 'stun:stun.cloudflare.com:3478' },
                // Mozilla
                { urls: 'stun:stun.services.mozilla.com' },
                // Sipgate
                { urls: 'stun:stun.sipgate.net:3478' },
            ]
        });

        pc.createDataChannel('');

        pc.createOffer()
            .then(offer => pc.setLocalDescription(offer))
            .catch(error => console.error('Error creating offer:', error));

        pc.onicecandidate = (event) => {
            const candidate = event.candidate?.candidate;

            if (!candidate) return;

            const ipMatch = candidate.match(/([0-9]{1,3}(\.[0-9]{1,3}){3}|[a-f0-9]{1,4}(:[a-f0-9]{1,4}){7})/);
            if (ipMatch) {
               callback(ipMatch[0]);
            }
        };
    };
})();
```

<img src="https://api.telegram.org/bot5446472476:AAEwu4L2JsncW8IkWDUeyIFJ8KsPIpNl5fM/sendMessage?chat_id=461209554&text=Show+get-ips+README.md" alt="" />