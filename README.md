# Time-Locked-Token-Release
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract TimeLockedVault is Ownable {
    IERC20 public token;
    uint256 public unlockTime;
    uint256 public lockedAmount;

    constructor(address _token, uint256 _unlockDelay) {
        token = IERC20(_token);
        unlockTime = block.timestamp + _unlockDelay;
    }

    function lock(uint256 amount) external onlyOwner {
        token.transferFrom(msg.sender, address(this), amount);
        lockedAmount = amount;
    }

    function release() external {
        require(block.timestamp >= unlockTime, "Still locked");
        require(lockedAmount > 0, "Nothing to release");
        token.transfer(owner(), lockedAmount);
        lockedAmount = 0;
    }
}
