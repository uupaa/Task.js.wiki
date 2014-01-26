```js
// @name: Task.xhr.js

(function(global) {

// --- variable --------------------------------------------
var Task = global.Task || require("Task");

// --- define ----------------------------------------------
// --- interface -------------------------------------------
Task["prototype"]["load"] = Task_load; // Task#load(url:URLString, param:Object = {}):this

// --- implement -------------------------------------------
function Task_load(url,     // @arg URLString:
                   param) { // @arg Object(= {}): { type, cors, header }
                            //   param.type - String(= "text"): "arrarybuffer", "blob", "document", "text", "json"
                            //   param.cors - Boolean(= false): CORS flag. true is withCredentials
                            //   param.header - Object(= {}): request header. { header: value, ... }
                            // @ret this:
                            // @desc: XHR.get wrapper
    param = param || {};
    param["type"] = param["type"] || "text";
    param["cors"] = param["cors"] || false;
    param["header"] = param["header"] || {};

//{@assert
    _if(param.constructor !== ({}).constructor, "invalid param");
    _if(param["type"] && typeof param["type"] !== "string", "invalid param.type value");
    _if(!/arrarybuffer|blob|document|text|json/.test(param["type"]), 'invalid param.type value, value are "arrarybuffer" or "blob" or "document" or "text" or "json"');
    _if(param["cors"] && typeof param["cors"] !== "boolean", "invalid param.cors value");
    _if(param["header"] && param.header.constructor !== ({}).constructor, "invalid param.header value");
//}@assert

    var that = this;
    var xhr = new XMLHttpRequest();

//{@backward
    if ( !("responseType" in xhr) ) {
        _backwardCompatibility_setEventHandlerForXHRLv1(that, xhr, url, param);
        return;
    }
//}@backward
    xhr["responseType"] = param["type"];
    xhr["onload"] = function(event) {
        that["pass"](event["target"]["response"], url, true); // memory compaction
    };
    xhr["onerror"] = function(event) {
        that["message"]("invalid request: " + url)["miss"]("", url, true); // memory compaction
    };
    xhr["open"]("GET", url);
    _setRequestHeader(xhr, param["header"]);
    xhr["withCredentials"] = param["cors"] ? true : false;
    xhr["send"]();

    return this;
}

//{@backward
function _backwardCompatibility_setEventHandlerForXHRLv1(that, xhr, url, param) {
    xhr["onreadystatechange"] = function() {
        if (xhr["readyState"] === 4) { // 4 = XMLHttpRequest.DONE
            var text = xhr["responseText"];

            switch (xhr["status"]) {
            case 200:
            case 201:
                switch (param["type"]) {
                case "arraybuffer":
                case "blob":
                    that.pass(_convert16BitBinaryStringToAsciiString(text), param["key"], true); // memory compaction
                    break;
                case "document":
                    that.pass(_decodeHTMLStringToHTMLDocumentElement(text), param["key"], true); // memory compaction
                    break;
                case "json":
                    that.pass(JSON.parse(text), param["key"], true); // memory compaction
                    break;
                case "text":
                default:
                    that.pass(text, param["key"], true); // memory compaction
                    break;
                }
                break;
            case 304:
            default:
                that.message(new TypeError(xhr["status"])).miss(null, param["key"], true); // memory compaction
            }
        }
    };
    xhr["open"]("GET", url, true);
    _setRequestHeader(xhr, param["header"]);
    _setBinaryResponse(xhr, param["type"]);
    xhr["withCredentials"] = param["cors"] ? true : false;
    xhr["send"]();
}
//}@backward

function _setRequestHeader(xhr,      // @arg XMLHttpRequest:
                           header) { // @arg Object: { name: value, ... }
    for (var name in header) {
        xhr["setRequestHeader"](name, header[name]);
    }
}

//{@backward
function _setBinaryResponse(xhr,    // @arg XMLHttpRequest:
                            type) { // @arg String: xhr.responseType. "arraybuffer", "blob", ...
    if (/^(arraybuffer|blob)$/.test(type)) {
        xhr["overrideMimeType"]("text/plain; charset=x-user-defined");
    }
}
//}@backward

//{@backward
function _convert16BitBinaryStringToAsciiString(binaryString) { // @arg BinaryString: Unicode(0x0000 〜 0xffff)
                                                                // @ret NumberArray: Unicode
    var rv = []; // NumberArray

    for (var i = 0, iz = binaryString.length; i < iz; ++i) {
        rv[i] = binaryString.charCodeAt(i) & 0xff;
    }
    return rv;
}
//}@backward

//{@backward
function _decodeHTMLStringToHTMLDocumentElement(htmlString) { // @arg HTMLString: "<html>...</html>"
                                                              // @ret HTMLDocumentElement:
    var doc = document["implementation"]["createHTMLDocument"]();

    doc["documentElement"]["innerHTML"] = htmlString;
    return doc;
}
//}@backward

//{@assert
function _if(booleanValue, errorMessageString) {
    if (booleanValue) {
        throw new Error(errorMessageString);
    }
}
//}@assert

})(this.self || global);

```


```js

if (typeof document !== "undefined") { // for Browser
    test.add([ testXHRLoad ]);
}

// Browser only
function testXHRLoad(taskRunner) {
    var url1 = "index.html";
    var url2 = "index.node.js";

    var task = new Task(2, function(err, args) {
        if (!err && // maybe... file:// url ?
            args.length === 0 &&
            args[url1].length && args[url2].length) {

            console.log("testXHRLoad ok");
            taskRunner && taskRunner.pass();
        } else {
            console.error("testXHRLoad ng");
            taskRunner && taskRunner.miss();
        }
    });
    task.load(url1);
    task.load(url2);
}
```