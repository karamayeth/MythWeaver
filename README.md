# MythWeaver
BaseMythWeaver
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title BaseMythWeaver - Myth Weaver (Pure Creative Entertainment)
 * @notice A completely original on-chain myth creation game.
 *         Input a seed word → Receive a unique short myth story generated on-chain.
 *         Collect stories and unlock legendary creator titles. Pure fun, no gambling.
 */

contract BaseMythWeaver {
    address public owner;

    struct Myth {
        string seedWord;
        string story;
        string theme;
        uint256 timestamp;
    }

    mapping(address => uint256) public weaveCount;
    mapping(address => Myth) public latestMyth;
    mapping(address => string) public playerTitle;
    mapping(address => uint256) private lastWeaveTime;

    uint256 public totalMythsWoven;

    string[7] public titles = [
        "Story Novice",
        "Tale Weaver",
        "Myth Keeper",
        "Legend Crafter",
        "Epic Bard",
        "Divine Storyteller",
        "Eternal Myth Lord"
    ];

    string[8] private themes = ["Creation", "Heroic", "Tragic", "Mysterious", "Cosmic", "Romantic", "Humorous", "Ancient"];

    event MythWoven(
        address indexed player,
        string seedWord,
        string theme,
        string story,
        string title,
        uint256 weaveNumber
    );

    constructor() {
        owner = msg.sender;
    }

    modifier onlyOwner() {
        require(msg.sender == owner, "Only owner can call");
        _;
    }

    /**
     * @notice Weave a new myth using a seed word (free, 40 seconds cooldown)
     * @param seedWord Any word or short phrase (max 24 characters)
     */
    function weaveMyth(string calldata seedWord) external {
        require(bytes(seedWord).length > 0 && bytes(seedWord).length <= 24, "Seed word invalid length");
        require(
            block.timestamp >= lastWeaveTime[msg.sender] + 40 seconds,
            "Please wait 40 seconds between weaves"
        );

        lastWeaveTime[msg.sender] = block.timestamp;
        weaveCount[msg.sender] += 1;
        totalMythsWoven += 1;

        uint256 seed = uint256(keccak256(abi.encodePacked(
            block.prevrandao,
            msg.sender,
            block.timestamp,
            totalMythsWoven,
            seedWord
        )));

        string memory theme = themes[seed % 8];

        // Generate different story styles based on randomness
        string memory story;
        if (seed % 3 == 0) {
            story = string(abi.encodePacked(
                "In a forgotten realm, ", seedWord, 
                " awakened as an ancient guardian. It brought forth eternal light and changed the fate of civilizations."
            ));
        } else if (seed % 3 == 1) {
            story = string(abi.encodePacked(
                "Legends speak of ", seedWord, 
                ", a mysterious force that wandered between stars. Wherever it passed, dreams became reality."
            ));
        } else {
            story = string(abi.encodePacked(
                "Once upon a cosmic dawn, ", seedWord, 
                " emerged from the void. Its power sparked laughter among gods and fear among mortals."
            ));
        }

        Myth memory newMyth = Myth({
            seedWord: seedWord,
            story: story,
            theme: theme,
            timestamp: block.timestamp
        });

        latestMyth[msg.sender] = newMyth;

        string memory newTitle = updateTitle(msg.sender);

        emit MythWoven(
            msg.sender,
            seedWord,
            theme,
            story,
            newTitle,
            weaveCount[msg.sender]
        );
    }

    function updateTitle(address player) internal returns (string memory) {
        uint256 count = weaveCount[player];
        uint256 milestone = 0;
        if (count >= 100) milestone = 6;
        else if (count >= 70) milestone = 5;
        else if (count >= 45) milestone = 4;
        else if (count >= 25) milestone = 3;
        else if (count >= 10) milestone = 2;
        else if (count >= 3) milestone = 1;

        string memory newTitle = titles[milestone];

        if (keccak256(bytes(playerTitle[player])) != keccak256(bytes(newTitle))) {
            playerTitle[player] = newTitle;
        }
        return newTitle;
    }

    function getMyLatestMyth() external view returns (
        string memory seedWord,
        string memory story,
        string memory theme,
        string memory title
    ) {
        Myth memory m = latestMyth[msg.sender];
        return (m.seedWord, m.story, m.theme, playerTitle[msg.sender]);
    }

    function getPlayerStats(address player) external view returns (
        uint256 totalWeaves,
        string memory title
    ) {
        return (weaveCount[player], playerTitle[player]);
    }

    function resetPlayer(address player) external onlyOwner {
        weaveCount[player] = 0;
        playerTitle[player] = titles[0];
        lastWeaveTime[player] = 0;
        delete latestMyth[player];
    }

    function withdraw() external onlyOwner {
        uint256 balance = address(this).balance;
        if (balance > 0) {
            (bool success, ) = payable(owner).call{value: balance}("");
            require(success, "Withdraw failed");
        }
    }

    receive() external payable {}
}
transaction hash	0x9be8c734009961e52aab10dab39a0094c9127c84cd1218b250a236ccf2e0265d
block hash	0x4950fd946b62795e9ddbb9457caa836b7c01fa2f432eaade7171499ae09e7c9d
