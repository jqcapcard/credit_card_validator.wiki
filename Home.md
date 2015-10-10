#!/usr/bin/env ruby
2	require 'rubygems'
3	require 'base_app'
4	require 'credit_card_validator'
5	
6	class CreditCardValidatorApp < BaseApp
7	  attr_accessor :allowed_card_types
8	
9	  def initialize
10	    self.allowed_card_types = CreditCardValidator::CARD_TYPES.keys.sort {|a,b| a.to_s <=> b.to_s }.map(&:to_s).join(",")
11	    super
12	  end
13	
14	  def command_line_arguments
15	    super | [
16	      ['a', 'allowed-card-types=s',   "Comma Delimited List of allowed card types (default is '#{self.allowed_card_types}')"],
17	      ['t', 'test-numbers-are-valid', "Allow test Credit Card Numbers to be considred valid."]
18	    ]
19	  end
20	
21	  def card_info card_num
8b322ad@kyleburtonhandle completely invalid numbers
kyleburton authored on Oct 19, 2011
22	    is_valid = CreditCardValidator::Validator::valid?(card_num)
23	    is_valid = false if is_valid.nil?
d56abef@kyleburtonsimple command line app
kyleburton authored on Oct 17, 2011
24	    { :is_allowed_card_type? => CreditCardValidator::Validator::is_allowed_card_type?(card_num),
25	      :luhn_valid?           => CreditCardValidator::Validator::verify_luhn(card_num),
26	      :card_type             => CreditCardValidator::Validator::card_type(card_num),
27	      :is_test_number?       => CreditCardValidator::Validator::is_test_number(card_num),
8b322ad@kyleburtonhandle completely invalid numbers
kyleburton authored on Oct 19, 2011
28	      :valid?                => is_valid }
d56abef@kyleburtonsimple command line app
kyleburton authored on Oct 17, 2011
29	  end
30	
31	  def validate_card card_num
32	      res = card_info card_num
33	      all_valid = false unless res[:valid?]
34	      if self.verbose
35	        puts [
36	          card_num,
37	          res[:is_allowed_card_type?],
38	          res[:luhn_valid?],
39	          res[:card_type],
40	          res[:is_test_number?],
41	          res[:valid?],
42	        ].join("\t")
43	      else
44	        puts [card_num,res[:valid?]].join("\t")
45	      end
46	  end
47	
48	  def validate_file fhandle
49	    fhandle.readlines.each do |line|
50	      line.chomp!
51	      validate_card line
52	    end
53	  end
54	
55	  def run
56	    CreditCardValidator::Validator.options[:test_numbers_are_valid] = self.test_numbers_are_valid
57	    CreditCardValidator::Validator.options[:allowed_card_types] = self.allowed_card_types.split(',').map(&:to_sym)
58	
59	    if self.verbose
60	      puts %w[card_number is_allowed_card_type? luhn_valid? card_type is_test_number? valid?].join("\t")
61	    else
62	      puts %w[card_number valid?].join("\t")
63	    end
64	
65	    all_valid = true
66	    if $stdin.tty?
67	      if ARGV.empty?
68	        $stderr.puts "Error: nothing to validate"
69	        exit 1
70	      end
71	
72	      ARGV.each do |thing|
73	        if File.exist? thing
74	          File.open(thing,'r') do |f|
75	            validate_file f
76	          end
77	        else
78	          validate_card thing
79	        end
80	      end
81	    else
82	      validate_file $stdin
83	    end
84	
85	    exit all_valid ? 0 : 1
86	  end
87	end
88	
89	