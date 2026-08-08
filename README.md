// ninja-security-test.js
// ใช้สำหรับ Test/Staging เท่านั้น

const MAX_LEVEL = 999;

function validateLevel(level) {
    if (typeof level !== "number") {
        return { pass: false, reason: "invalid type" };
    }

    if (!Number.isInteger(level)) {
        return { pass: false, reason: "must be integer" };
    }

    if (level < 1 || level > MAX_LEVEL) {
        return { pass: false, reason: "level out of range" };
    }

    return { pass: true };
}

const tests = [
    ["Normal Level", 10],
    ["Minimum Level", 1],
    ["Maximum Level", 999],
    ["Zero Level", 0],
    ["Negative Level", -1],
    ["Overflow Level", 999999999],
    ["Decimal Level", 12.5],
    ["String Level", "999"],
    ["Null Level", null]
];

console.log("🥷 NINJA SECURITY TEST");
console.log("======================");

for (const [name, value] of tests) {
    const result = validateLevel(value);

    console.log(
        `${result.pass ? "PASS" : "BLOCK"} | ${name} |`,
        value,
        result.reason ? `| ${result.reason}` : ""
    );
}

// จำลอง Client/Server mismatch
function testClientTampering(clientLevel, serverLevel) {
    console.log("\n--- CLIENT TAMPER TEST ---");

    console.log("Client:", clientLevel);
    console.log("Server:", serverLevel);

    if (clientLevel !== serverLevel) {
        console.log("BLOCK | Client/Server mismatch detected");
        return false;
    }

    console.log("PASS | Values match");
    return true;
}

testClientTampering(999, 12);
testClientTampering(12, 12);

