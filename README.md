# Simple-Charity-Fundraiser
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract CharityFundraiser {
    address public charityWallet;
    uint256 public totalRaised;
    uint256 public targetAmount;

    event DonationReceived(address donor, uint256 amount);

    constructor(address _charityWallet, uint256 _target) {
        charityWallet = _charityWallet;
        targetAmount = _target;
    }

    function donate() public payable {
        totalRaised += msg.value;
        emit DonationReceived(msg.sender, msg.value);
    }

    function withdrawToCharity() public {
        require(msg.sender == charityWallet, "Only charity");
        require(totalRaised >= targetAmount, "Target not reached");
        payable(charityWallet).transfer(address(this).balance);
    }
}
